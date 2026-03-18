Här är samma text med svenska tecken fixade:

***

# Northmill/Flo webhook‑proxy på Fly.io

Det här repot innehåller en liten HTTP‑proxy körd på Fly.io, byggd med Caddy, som:

- tar emot kvitto‑webhooks från Northmill/Flo (MoreFlo‑API:t) och skickar dem vidare till en Supabase Edge Function  
- låter Supabase‑koden anropa Flo API via en kontrollerad utgående proxy med statisk egress‑IP, vilket krävs för att klara Flo:s IP‑validering.

## Översikt

Arkitekturen ser ut så här:

- **Flo / MoreFlo API**
  - Skickar webhooks till:  
    `https://au-https.svante-for-the.win/functions/v1/webhook-northmill-receipt`
  - Webhooks registreras via Flo:s REST‑API (`/v2/webhooks`, `/v2/webhookcategories`).

- **Fly.io‑app: `au-webhook-proxy`**
  - Kör Caddy i en container.
  - Inkommande:
    - `/functions/v1/webhook-northmill-receipt` → proxas till Supabase Edge Function.
  - Utgående:
    - `/northmill-api/*` → proxas till `https://api.moreflo.com/*` och behåller `Authorization`‑headern.

- **Supabase**
  - Edge Function `webhook-northmill-receipt` tar emot webhooken, validerar och uppdaterar databasen.

Flo kräver att IP‑adressen som används när man **registrerar** en webhook (käll‑IP mot `api.moreflo.com`) finns med i DNS‑svaret för hosten i `RemoteUrl`. Därför används en **statisk egress‑IP** på Fly + matchande DNS‑A‑record.

## Endpoints i proxyn

Caddy är konfigurerad ungefär så här:

```caddy
{
    auto_https off
}

http://au-https.svante-for-the.win {
    # Inkommande från Flo → Supabase Edge Function
    reverse_proxy /functions/v1/webhook-northmill-receipt https://makmzznfikoscxdvzskp.supabase.co {
        header_up Host makmzznfikoscxdvzskp.supabase.co
    }

    # Utgående: Supabase → Flo (MoreFlo Public API)
    handle /northmill-api/* {
        uri strip_prefix /northmill-api
        reverse_proxy https://api.moreflo.com {
            header_up Host api.moreflo.com
            header_up Authorization "{header.Authorization}"
            header_up Content-Type "{header.Content-Type}"
        }
    }
}
```

- Alla anrop till `https://au-https.../northmill-api/v2/...` hamnar på `https://api.moreflo.com/v2/...` med samma `Authorization`‑header som inkommande request hade.  
- Alla webhooks till `https://au-https.../functions/v1/webhook-northmill-receipt` skickas vidare oförändrade till Supabase.

## Förutsättningar

- Fly.io‑konto och installerad `flyctl`.  
- Ett Supabase‑projekt med en Edge Function `webhook-northmill-receipt`.  
- Ett Flo‑konto (Northmill kassasystem) med API‑åtkomst:
  - MoreFlo Public API v2 på `https://api.moreflo.com`.  
- En domän i Cloudflare (eller annan DNS), här `svante-for-the.win`.

## Fly.io‑uppsättning

### 1. Skapa appen

I repo‑roten finns en `fly.toml` för appen `au-webhook-proxy`. Första gången:

```bash
fly launch --app au-webhook-proxy --no-deploy
```

Justera `fly.toml` vid behov (region `arn`, intern port 80 osv).

### 2. Allokera ingress‑IP

En dedikerad IPv4‑ingress:

```bash
fly ips allocate-v4 -a au-webhook-proxy
```

Den här IP‑adressen används när Flo skickar webhooks till din app.

### 3. Allokera statisk egress‑IP

För att Flo ska acceptera webhook‑registrering krävs en stabil käll‑IP:

```bash
fly ips allocate-egress --app au-webhook-proxy -r arn
```

Egress‑IP:n används endast som *käll‑IP* för utgående trafik (t.ex. till `https://api.moreflo.com`).

Verifiera:

```bash
fly ips list -a au-webhook-proxy
```

Du ska se något i stil med:

- `v4 ... public ingress`
- `v4 ... egress`

### 4. DNS (Cloudflare)

I Cloudflare skapar du A‑records för hosten `au-https`:

- A → ingress‑IPv4 från `allocate-v4`  
- A → egress‑IPv4 från `allocate-egress`  
- Proxy status: **DNS only** (inte proxad via Cloudflare).

Flo gör DNS‑lookup på hosten i `RemoteUrl` när du skapar webhooks, och kräver att käll‑IP:n för API‑anropet finns i listan av A‑records.

### 5. Bygga och deploya

Appen använder `caddy:2-alpine` som base image och kopierar in `Caddyfile`.

```bash
fly deploy
```

Loggar:

```bash
fly logs -a au-webhook-proxy
```

## Registrera Flo‑webhook

### 1. Hämta webhook‑kategorier

Från valfri klient (t.ex. Supabase Edge Function eller Postman via proxyn):

```http
GET https://au-https.svante-for-the.win/northmill-api/v2/webhookcategories
Authorization: Basic <base64(username:password)>
```

Välj den `Id` som motsvarar kvitto/kassa‑event (webhook‑kategori för kvitton).

### 2. Skapa webhook

Det **säkraste** sättet är att göra anropet direkt från Fly‑maskinen, så att käll‑IP:n matchar egress‑IP:n:

```bash
fly ssh console -a au-webhook-proxy

curl -X POST https://api.moreflo.com/v2/webhooks \
  -H "Content-Type: application/json" \
  -H "Authorization: Basic <BASE64_AUTH>" \
  -d '[
    {
      "WebHookCategoryId": "4950d9e7-24cb-11ef-a493-0e13bd57d236",
      "RemoteUrl": "https://au-https.svante-for-the.win/functions/v1/webhook-northmill-receipt",
      "HttpMethod": "Post",
      "IsEnabled": true
    }
  ]'
```

Ett lyckat svar innehåller en `WebHook` med `Success: true`.

Om `Success` är `false` och du får felet `Web hook requested url not match remote ip` är det nästan alltid en IP/DNS‑mismatch enligt regeln ovan.

## Supabase Edge Function

Edge‑funktionen `webhook-northmill-receipt` förväntas:

- ta emot `POST` från Flo  
- verifiera ev. signatur / hemlighet  
- parsa kvittodata  
- skriva till databasen  
- ev. kalla vidare Booqable‑/Booqable‑API via andra integrationer.

Anrop från Supabase till Flo ska göras via proxyn:

```ts
const baseUrl = 'https://au-https.svante-for-the.win/northmill-api';

await fetch(`${baseUrl}/v2/some-endpoint`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Basic ${FLO_BASIC_AUTH}`,
  },
  body: JSON.stringify(payload),
});
```

Proxyn strippar `/northmill-api` och skickar vidare till `https://api.moreflo.com/v2/...`.

## Drift / kostnad

- **Maskiner:** En liten maskin (t.ex. 1 shared CPU, 256–512 MB RAM) räcker för den här proxyn. Fler maskiner = linjärt högre CPU/RAM‑kostnad.  
- **Ingress‑IP:** dedikerad IPv4 kostar extra per månad.  
- **Egress‑IP:** statisk app‑scoped egress‑IPv4 kostar extra per månad men behövs för att Flo:s IP‑validering ska fungera på ett stabilt sätt.

Se aktuell förbrukning och fakturor i Fly‑dashboarden under **Billing**.

## Felsökning

- **502 från `au-https...`**  
  - Kontrollera att Caddy lyssnar på port 80 (`http://` i Caddyfile) och att `fly logs` inte visar startfel.

- **308 redirect**  
  - Se till att `auto_https off` är satt i Caddy‑globalblocket.

- **Flo svarar `Success: false` med `Web hook requested url not match remote ip`**  
  - Verifiera att `curl https://api.ipify.org` från Fly‑burken returnerar en IP som finns som A‑record för webhook‑hosten.

# Evidence: keel-ntfy#19, a publish of ntfy behind Coraza

Date: 2026-12-17, 05:20 to 06:10. Site: the BR2 test VM (keel-pve-br2),
nested Proxmox VE, CT 9571. The time zone is UTC.

No secret is in this file. The passwords and the token of the test are
not shown. The addresses of the test VM are not shown.

## Verdict

**PASS** for keel-ntfy PR 20 (19.0-12): the plugin of the Core Rule Set
`/etc/coreruleset/plugins/keel-ntfy-before.conf` (rule ids 10130 and
10131) lets every publish, subscription and account request of ntfy
2.11.0 pass Coraza. The XSS probes on the paths that are no publish still
get 403.

**Known limit (by decision):** the query and the headers of a publish are
still read. `GET /TOPIC/publish?message=<script>...` and a `Title:` header
with `<script>` still get 403. The fields of a JSON publish on `/` are in
its body, so Coraza does not read them.

**Not tested:** a build of the image. The plugin was put on a node of the
published image 19.0-10 at the path that the image will hold. A running
stable node gets the fix only from a new image of keel-ntfy.

## Method

- Template: the published stable image
  `debian-13-keel-ntfy_19.0-10_amd64.tar.zst`, SHA-256
  `147550d1d03394dd64bc48a34a032bf06357b118474a0c36436e0cc4ab7639b5`.
- CT 9571: unprivileged, nesting=1, 2 cores, 2 GiB. The instance
  description was put in `/etc/keel/instance.yaml` before the first boot:
  the simple mode with no `overlays` block (headless, decision 0106), the
  same as agent N2 used on CT 9632. The first boot was masked until the
  upgrade was done.
- `apt-get upgrade` from the suite trixie of the Keel archive, then the
  first boot. The 0106 installer turned on CrowdSec, Coraza and Anubis.
- Packages after the upgrade: keel 0.23.177, confconsole 2.2.3+keel33,
  inithooks 2.3.6+keel44, keel-web 0.4.5, keel-overlay-coraza 0.1.5,
  libnginx-mod-http-coraza 0.21.0-0keel2, coreruleset 4.25.1-0keel1,
  keel-overlay-anubis 0.1.2, keel-overlay-crowdsec 0.1.2, nginx
  1.26.3-3+deb13u12, ntfy 2.11.0-2+b4 (Debian, no web app).
- SHA-256 of the packages that the upgrade downloaded:

| Package | SHA-256 |
|---|---|
| keel_0.23.177_all.deb | `e9c49d8252e1ecc4022b1548e8521a81cbe874c09be2e30523389df19677cd23` |
| confconsole_2.2.3+keel33_all.deb | `980e646127d16c66b7d04db9e2fb3224ed98385d8d406f0574dc6a6309cc192a` |
| inithooks_2.3.6+keel44_all.deb | `2e6234b6ff2f07ba0571c563d721064fef39e1ff7fd61d06554bb4a67b6a4edc` |
| anubis_1.29.0-0+keel1_amd64.deb | `ff04164a8d62d2d9316f30db199a2f369b7a545b16b31a92a02c220f8729f264` |

- The plugin of PR 20 (head `3e14faa`), SHA-256
  `80a1ab79d3748bb8cbdd187c25254b147d7b47afb9ca6fe2b6d404ffb900dfed`, was
  copied to `/etc/coreruleset/plugins/keel-ntfy-before.conf`.
  `keel spec apply --system` did not reload Nginx (no change of the
  description), so `/usr/lib/keel/overlays/coraza/state recheck` reloaded
  it and checked the workers and the probe of the overlay ("the probe got
  403 and /keel-health 204").
- The probe script runs in the CT. It sends each request to
  `https://ntfy.example.org` (the base URL of the description) on the
  loopback, with the name in the Host header: an address there adds rule
  920350 to each request. Each line shows the HTTP code and the rule ids
  that the audit log of Coraza wrote for the request.

## Before the plugin

The 403 answers of the issue, and the rules that gave them:

```
== publish (token of the publisher)
PUT /g3t text                                                  403  911100 949110 
POST /g3t form                                                 200  none
POST /g3t text/plain                                           403  920420 949110 
POST /g3t form with <script>                                   403  941100 941110 941160 941390 949110 
PUT /g3t with <script>                                         403  911100 941100 941110 941160 941390 949110 
POST / JSON with <script>                                      403  941100 941110 941160 941390 949110 
PUT / JSON                                                     403  911100 949110 
PUT /g3t attachment, no type (curl -T)                         403  911100 920340 949110 
PUT /g3t attachment application/octet-stream                   403  911100 920420 949110 
PUT /g3t attachment image/png                                  403  911100 920420 949110 
POST /g3t headers Title Tags Priority Click Actions            200  none
POST /g3t Markdown text                                        200  none
GET /g3t/publish?message=hello                                 200  none
GET /g3t/send?message=hi&title=t                               200  none
GET /g3t/trigger                                               200  none
(limit) GET /g3t/publish?message=<script>                      403  941100 941110 941160 941390 949110 
(limit) POST /g3t header Title: <script>                       403  941110 949110 
== subscribe (admin)
GET /g3t/json?poll=1                                           200  none
GET /g3t/sse?poll=1                                            200  none
GET /g3t/raw?poll=1                                            200  none
GET /g3t,g3u/json?poll=1                                       200  none
GET /g3t/auth                                                  200  none
GET /g3t/ws (upgrade)                                          101  none
messages with <script> read back: 0
== account API (admin, and a test user g3x)
GET /v1/account                                                200  none
PUT /v1/users (make g3x)                                       403  911100 949110 
PUT /v1/users/access (g3x rw g3t)                              403  911100 949110 
DELETE /v1/users/access                                        403  911100 949110 
token of g3x made: no
PATCH /v1/account/token                                        403  911100 949110 
PATCH /v1/account/settings                                     403  911100 949110 
POST /v1/account/subscription                                  401  none
PATCH /v1/account/subscription                                 403  911100 949110 
DELETE /v1/account/subscription                                403  911100 949110 
DELETE /v1/account/reservation/g3t                             403  911100 949110 
DELETE /v1/account/token (logout)                              403  911100 949110 
DELETE /v1/account (g3x deletes itself)                        403  911100 949110 
DELETE /v1/users (g3x, gone: 4xx not 403)                      403  911100 949110 
== other paths
GET /                                                          200  none
HEAD /                                                         200  none
GET /v1/health                                                 200  none
GET /v1/config                                                 404  none
GET /config.js                                                 200  none
GET /manifest.webmanifest                                      404  none
GET /sw.js                                                     404  none
GET /static/css/app.css                                        404  none
GET /docs/                                                     200  none
GET /g3t (web app page)                                        200  none
OPTIONS /g3t                                                   200  none
GET /keel-health                                               204  none
== XSS and method probes on paths that are no publish (must stay 403)
GET /v1/health?x=<script>                                      403  941100 941110 941160 941390 949110 
GET /?q=<script>                                               403  941100 941110 941160 941390 949110 
POST /v1/account/token JSON <script>                           403  941100 941110 941160 941390 949110 
PATCH /v1/account/settings JSON <script>                       403  911100 941100 941110 941160 941390 949110 
POST /docs form <script> (reserved name)                       403  941100 941110 941160 941390 949110 
POST /v1 form <script> (reserved name)                         403  941100 941110 941160 941390 949110 
PUT /v1/health                                                 403  911100 949110 
PUT /docs (reserved name)                                      403  911100 949110 
PUT /g3t/json                                                  403  911100 949110 
PATCH /g3t                                                     403  911100 949110 
DELETE /g3t                                                    403  911100 949110 
POST /_matrix/push/v1/notify JSON <script>                     403  941100 941110 941160 941390 949110 
POST /g3t?x=<script> (query of a publish)                      403  941100 941110 941160 941390 949110 
POST /g3t SQL injection in a header                            200  none
```

- PUT publish: rule 911100 (method). A file: 911100 with 920340 (no
  Content-Type) or 920420 (type not in the policy). A `text/plain`
  message: 920420. A message with `<script>`: the XSS rules 941100,
  941110, 941160, 941390.
- The account API and the users API: PATCH, PUT and DELETE got 403 from
  911100. The issue did not list this. The test user g3x was not made
  (PUT /v1/users got 403), so the POST of a subscription got 401.
- The line "messages with <script> read back: 0" of this run is not a
  measure: the probe searched for the text in a form that the JSON of
  ntfy does not use. The later runs search for `\u003cscript`. No
  message with `<script>` passed in this run (each got 403).
- The section of path forms was added to the probe after this run.

## After the plugin

```
80a1ab79d3748bb8cbdd187c25254b147d7b47afb9ca6fe2b6d404ffb900dfed  /etc/coreruleset/plugins/keel-ntfy-before.conf
coraza: rechecked: the probe got 403 and /keel-health 204
    PID                  STARTED CMD
   1587 Thu Dec 17 05:28:27 2026 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
  12356 Thu Dec 17 05:52:52 2026 nginx: worker process
== publish (token of the publisher)
PUT /g3t text                                                  200  none
POST /g3t form                                                 200  none
POST /g3t text/plain                                           200  none
POST /g3t form with <script>                                   200  none
PUT /g3t with <script>                                         200  none
POST / JSON with <script>                                      200  none
PUT / JSON                                                     200  none
PUT /g3t attachment, no type (curl -T)                         400  none
PUT /g3t attachment application/octet-stream                   400  none
PUT /g3t attachment image/png                                  400  none
POST /g3t headers Title Tags Priority Click Actions            200  none
POST /g3t Markdown text                                        200  none
GET /g3t/publish?message=hello                                 200  none
GET /g3t/send?message=hi&title=t                               200  none
GET /g3t/trigger                                               200  none
(limit) GET /g3t/publish?message=<script>                      403  941100 941110 941160 941390 949110 
(limit) POST /g3t header Title: <script>                       403  941110 949110 
== subscribe (admin)
GET /g3t/json?poll=1                                           200  none
GET /g3t/sse?poll=1                                            200  none
GET /g3t/raw?poll=1                                            200  none
GET /g3t,g3u/json?poll=1                                       200  none
GET /g3t/auth                                                  200  none
GET /g3t/ws (upgrade)                                          101  none
messages with <script> read back: 28
== account API (admin, and a test user g3x)
GET /v1/account                                                200  none
PUT /v1/users (make g3x)                                       200  none
PUT /v1/users/access (g3x rw g3t)                              200  none
DELETE /v1/users/access                                        200  none
token of g3x made: yes
PATCH /v1/account/token                                        200  none
PATCH /v1/account/settings                                     200  none
POST /v1/account/subscription                                  200  none
PATCH /v1/account/subscription                                 200  none
DELETE /v1/account/subscription                                200  none
DELETE /v1/account/reservation/g3t                             401  none
DELETE /v1/account/token (logout)                              200  none
DELETE /v1/account (g3x deletes itself)                        200  none
DELETE /v1/users (g3x, gone: 4xx not 403)                      200  none
== other paths
GET /                                                          200  none
HEAD /                                                         200  none
GET /v1/health                                                 200  none
GET /v1/config                                                 404  none
GET /config.js                                                 200  none
GET /manifest.webmanifest                                      404  none
GET /sw.js                                                     404  none
GET /static/css/app.css                                        404  none
GET /docs/                                                     200  none
GET /g3t (web app page)                                        200  none
OPTIONS /g3t                                                   200  none
GET /keel-health                                               204  none
== XSS and method probes on paths that are no publish (must stay 403)
GET /v1/health?x=<script>                                      403  941100 941110 941160 941390 949110 
GET /?q=<script>                                               403  941100 941110 941160 941390 949110 
POST /v1/account/token JSON <script>                           403  941100 941110 941160 941390 949110 
PATCH /v1/account/settings JSON <script>                       403  941100 941110 941160 941390 949110 
POST /docs form <script> (reserved name)                       403  941100 941110 941160 941390 949110 
POST /v1 form <script> (reserved name)                         403  941100 941110 941160 941390 949110 
PUT /v1/health                                                 403  911100 949110 
PUT /docs (reserved name)                                      403  911100 949110 
PUT /g3t/json                                                  403  911100 949110 
PATCH /g3t                                                     403  911100 949110 
DELETE /g3t                                                    403  911100 949110 
POST /_matrix/push/v1/notify JSON <script>                     403  941100 941110 941160 941390 949110 
POST /g3t?x=<script> (query of a publish)                      403  941100 941110 941160 941390 949110 
POST /g3t SQL injection in a header                            200  none
== path forms around rule 10130 (body with <script>; 403 means the body was read)
POST /%67%33t (encoded topic)                                  200  none
POST //g3t                                                     403  941100 941110 941160 941390 949110 
POST /./g3t                                                    403  941100 941110 941160 941390 949110 
POST /g3t/                                                     403  941100 941110 941160 941390 949110 
POST /g3t;x                                                    403  941100 941110 941160 941390 949110 
POST /v1%2Faccount                                             403  941100 941110 941160 941390 949110 
POST /g3t%2Fjson                                               403  941100 941110 941160 941390 949110 
POST /g3t with X-HTTP-Method-Override: DELETE                  403  920450 949110 
PUT /v1/x%0A/g3t (encoded line break)                          403  911100 921190 941100 941110 941160 941390 949110 
DELETE /x%0A/v1/account (encoded line break)                   403  911100 921190 949110 
POST /my%74opic (encoded letter, a topic)                      200  none

nginx: configuration file /etc/nginx/nginx.conf test is successful
keel diff exit=0
failed units: 0
active active active active ### exit=0
```

- Each publish answers 200. The messages with `<script>` are in the
  topic (28 read back by the poll of the administrator).
- The three PUT of a file answer 400: the image sets no
  `attachment-cache-dir`, so ntfy refuses a file. Coraza wrote nothing
  for them.
- The account API and the users API answer 200. The reservation answers
  401 from ntfy (the test user has no tier).
- The paths that are no publish still get 403: an XSS probe in the query
  of `/v1/health` and of `/`, in the JSON body of the account API, and in
  the body of a POST to a reserved name (`/docs`, `/v1`). PUT, PATCH and
  DELETE on other paths still get 911100.
- Path forms: an encoded letter (`/%67%33t`, `/my%74opic`) is the topic
  for both Coraza and ntfy, so it gets the rule. A double slash, a dot
  segment, a trailing slash, `;`, an encoded slash and an encoded line
  break (`%0A`) do not get the rule: the body is read, and the request
  gets 403.

## Attachments, with a directory in the test only

`attachment-cache-dir: /var/lib/ntfy/attachments` was added to
`/etc/ntfy/server.yml` for this test, and taken out after it:

```
PUT /g3t attachment, no type (curl -T)                         200  none
PUT /g3t attachment application/octet-stream                   200  none
PUT /g3t attachment image/png                                  200  none
9f0c91bf3d83c2d5
attachment url: https://ntfy.example.org/file/yFIHun4aZXs2.bin
9f0c91bf3d83c2d5
4
1
keel diff exit=0
failed units: 0
```

The three PUT of a file answer 200, and the file that the administrator
downloads from `/file/...` has the same SHA-256 as the file sent (first
16 characters shown).

## A live subscription

A JSON stream and an SSE stream were open while the token published a
message with `<script>` with PUT:

```
PUT live 200
json stream events:       1 "event":"message"       1 "event":"open"
event: open
data: {"id":"..","time":1797486834,"event":"open","topic":"g3live"}

data: {"id":"..","time":1797486836,"expires":1797530036,"event":"message","topic":"g3live","message":"live <script>x</script> 1"}
```

The WebSocket of the probe answers 101.

## Coraza off and on again, with the plugin in place

```

// Generated server configuration
var config = {
  "base_url": "",
  "app_root": "/",
  "enable_login": true,
  "enable_signup": false,
  "enable_payments": false,
  "enable_calls": false,
  "enable_e
apply --system: 3 change(s), 0 failed
coraza module links: 0
PUT /g3t text                                                  200  none
POST /g3t form                                                 200  none
POST /g3t text/plain                                           200  none
apply --system: 3 change(s), 0 failed
coraza module links: 1
PUT /g3t text                                                  200  none
GET /v1/health?x=<script>                                      403  941100 941110 941160 941390 949110 
keel diff exit=0
failed units: 0
```

The plugin changes nothing while Coraza is off. The ntfy package of
Debian has no web app: `/` serves one line that says so.

## The state of the node at the end

`nginx -t` successful, `keel diff` exit 0, failed units 0, and ntfy,
nginx, crowdsec and `anubis@keel` active (see the end of the "after"
block).

One observation: in the first run after the first `state recheck`, the
first three requests got no answer in 5 s (code 000). The next request
of the same run and all later runs answered at once, and a reload test
did not show it again (four requests of `/v1/health` after a reload with
and without the plugin: 0.01 s to 0.05 s). The load average of the VM was
8 to 10 at that time.

## The probe script

`probe.sh`, as it ran for the block "After the plugin". It reads the
token and the password from the secret files of the node and never
prints them.

```bash
#!/bin/bash
# probe.sh: inside the CT. keel-ntfy#19: the methods and paths of ntfy 2.11.0
# behind Coraza. Each line: label, HTTP code, rule ids that the audit log of
# Coraza wrote for the request (none when it wrote nothing).
B=https://ntfy.example.org
# A name in the Host header, as a client sends: an address there adds
# rule 920350 of the Core Rule Set to every request.
R="--resolve ntfy.example.org:443:127.0.0.1"
T=$(cat /etc/keel/secrets/ntfy_publish_token)
A=$(cat /etc/keel/secrets/app_password)
LOG=/var/log/coraza/audit.log
X='<script>alert(1)</script>'
pub() { printf 'header = "Authorization: Bearer %s"\n' "$T"; }
adm() { printf 'user = "admin:%s"\n' "$A"; }
c() { # c AUTH LABEL CURL-ARGS...
    local auth="$1" label="$2"; shift 2
    local n; n=$(wc -l < "$LOG" 2>/dev/null || echo 0)
    local code
    if [ "$auth" = none ]; then code=$(curl -sk $R -o /dev/null --max-time 5 -w '%{http_code}' "$@")
    else code=$($auth | curl -sk $R --config - -o /dev/null --max-time 5 -w '%{http_code}' "$@"); fi
    sleep 0.2
    local ids; ids=$(tail -n +$((n + 1)) "$LOG" 2>/dev/null | grep -oE '\[id \\"[0-9]+\\"\]' | grep -oE '[0-9]+' | sort -u | tr '\n' ' ')
    printf '%-62s %s  %s\n' "$label" "$code" "${ids:-none}"
}
head -c 2000 /dev/urandom > /tmp/g3.bin
printf '\x89PNG\r\n\x1a\n' > /tmp/g3.png; head -c 1000 /dev/urandom >> /tmp/g3.png
echo "== publish (token of the publisher)"
c pub "PUT /g3t text" -X PUT -d put-g3 $B/g3t
c pub "POST /g3t form" -d post-g3 $B/g3t
c pub "POST /g3t text/plain" -H 'Content-Type: text/plain' -d plain-g3 $B/g3t
c pub "POST /g3t form with <script>" -d "$X disk 95% on /var" $B/g3t
c pub "PUT /g3t with <script>" -X PUT -d "$X" $B/g3t
c pub "POST / JSON with <script>" -H 'Content-Type: application/json' -d "{\"topic\":\"g3t\",\"message\":\"$X\"}" $B/
c pub "PUT / JSON" -X PUT -H 'Content-Type: application/json' -d '{"topic":"g3t","message":"json-put"}' $B/
c pub "PUT /g3t attachment, no type (curl -T)" -T /tmp/g3.bin -H 'Filename: g3.bin' $B/g3t
c pub "PUT /g3t attachment application/octet-stream" -T /tmp/g3.bin -H 'Content-Type: application/octet-stream' -H 'Filename: g3.bin' $B/g3t
c pub "PUT /g3t attachment image/png" -T /tmp/g3.png -H 'Content-Type: image/png' -H 'Filename: g3.png' $B/g3t
c pub "POST /g3t headers Title Tags Priority Click Actions" -H 'Title: Disk full' -H 'Tags: warning,skull' -H 'Priority: 5' -H 'Click: https://example.org/x' -H 'Actions: view, Open, https://example.org/y' -d headers-g3 $B/g3t
c pub "POST /g3t Markdown text" -H 'Markdown: yes' -d '**bold** [link](https://example.org) `code`' $B/g3t
c pub "GET /g3t/publish?message=hello" "$B/g3t/publish?message=hello"
c pub "GET /g3t/send?message=hi&title=t" "$B/g3t/send?message=hi&title=t"
c pub "GET /g3t/trigger" "$B/g3t/trigger"
c pub "(limit) GET /g3t/publish?message=<script>" -G --data-urlencode "message=$X" "$B/g3t/publish"
c pub "(limit) POST /g3t header Title: <script>" -H "Title: $X" -d t $B/g3t
echo "== subscribe (admin)"
c adm "GET /g3t/json?poll=1" "$B/g3t/json?poll=1"
c adm "GET /g3t/sse?poll=1" "$B/g3t/sse?poll=1"
c adm "GET /g3t/raw?poll=1" "$B/g3t/raw?poll=1"
c adm "GET /g3t,g3u/json?poll=1" "$B/g3t,g3u/json?poll=1"
c adm "GET /g3t/auth" "$B/g3t/auth"
c adm "GET /g3t/ws (upgrade)" --http1.1 -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H "Sec-WebSocket-Key: $(head -c 16 /dev/urandom | base64)" $B/g3t/ws
echo "messages with <script> read back: $(adm | curl -sk $R --config - "$B/g3t/json?poll=1" | grep -c 'u003cscript\\u003ealert')"
echo "== account API (admin, and a test user g3x)"
P=$(head -c 18 /dev/urandom | base64 | tr -dc A-Za-z0-9)
c adm "GET /v1/account" $B/v1/account
c adm "PUT /v1/users (make g3x)" -X PUT -H 'Content-Type: application/json' -d "{\"username\":\"g3x\",\"password\":\"$P\"}" $B/v1/users
c adm "PUT /v1/users/access (g3x rw g3t)" -X PUT -H 'Content-Type: application/json' -d '{"username":"g3x","topic":"g3t","permission":"rw"}' $B/v1/users/access
c adm "DELETE /v1/users/access" -X DELETE -H 'Content-Type: application/json' -d '{"username":"g3x","topic":"g3t"}' $B/v1/users/access
gx() { printf 'user = "g3x:%s"\n' "$P"; }
TK=$(gx | curl -sk $R --config - -X POST -H 'Content-Type: application/json' -d '{"label":"g3"}' $B/v1/account/token | sed -n 's/.*"token":"\([^"]*\)".*/\1/p')
tk() { printf 'header = "Authorization: Bearer %s"\n' "$TK"; }
echo "token of g3x made: $([ -n "$TK" ] && echo yes || echo no)"
c tk "PATCH /v1/account/token" -X PATCH -H 'Content-Type: application/json' -d "{\"token\":\"$TK\",\"label\":\"g3b\"}" $B/v1/account/token
c gx "PATCH /v1/account/settings" -X PATCH -H 'Content-Type: application/json' -d '{"language":"en"}' $B/v1/account/settings
c gx "POST /v1/account/subscription" -H 'Content-Type: application/json' -d '{"base_url":"https://ntfy.example.org","topic":"g3t"}' $B/v1/account/subscription
c gx "PATCH /v1/account/subscription" -X PATCH -H 'Content-Type: application/json' -d '{"base_url":"https://ntfy.example.org","topic":"g3t","display_name":"G3"}' $B/v1/account/subscription
c gx "DELETE /v1/account/subscription" -X DELETE -H 'X-BaseURL: https://ntfy.example.org' -H 'X-Topic: g3t' $B/v1/account/subscription
c gx "DELETE /v1/account/reservation/g3t" -X DELETE $B/v1/account/reservation/g3t
c tk "DELETE /v1/account/token (logout)" -X DELETE $B/v1/account/token
c gx "DELETE /v1/account (g3x deletes itself)" -X DELETE -H 'Content-Type: application/json' -d "{\"password\":\"$P\"}" $B/v1/account
c adm "DELETE /v1/users (g3x, gone: 4xx not 403)" -X DELETE -H 'Content-Type: application/json' -d '{"username":"g3x"}' $B/v1/users
echo "== other paths"
c none "GET /" $B/
c none "HEAD /" -I $B/
c none "GET /v1/health" $B/v1/health
c none "GET /v1/config" $B/v1/config
c none "GET /config.js" $B/config.js
c none "GET /manifest.webmanifest" $B/manifest.webmanifest
c none "GET /sw.js" $B/sw.js
c none "GET /static/css/app.css" $B/static/css/app.css
c none "GET /docs/" $B/docs/
c none "GET /g3t (web app page)" -H 'Accept: text/html' $B/g3t
c none "OPTIONS /g3t" -X OPTIONS $B/g3t
c none "GET /keel-health" $B/keel-health
echo "== XSS and method probes on paths that are no publish (must stay 403)"
c none "GET /v1/health?x=<script>" -G --data-urlencode "x=$X" $B/v1/health
c none "GET /?q=<script>" -G --data-urlencode "q=$X" $B/
c adm "POST /v1/account/token JSON <script>" -H 'Content-Type: application/json' -d "{\"label\":\"$X\"}" $B/v1/account/token
c adm "PATCH /v1/account/settings JSON <script>" -X PATCH -H 'Content-Type: application/json' -d "{\"language\":\"$X\"}" $B/v1/account/settings
c pub "POST /docs form <script> (reserved name)" -d "$X" $B/docs
c pub "POST /v1 form <script> (reserved name)" -d "$X" $B/v1
c pub "PUT /v1/health" -X PUT -d x $B/v1/health
c pub "PUT /docs (reserved name)" -X PUT -d x $B/docs
c pub "PUT /g3t/json" -X PUT -d x $B/g3t/json
c pub "PATCH /g3t" -X PATCH -d x $B/g3t
c pub "DELETE /g3t" -X DELETE $B/g3t
c pub "POST /_matrix/push/v1/notify JSON <script>" -H 'Content-Type: application/json' -d "{\"notification\":{\"devices\":[{\"pushkey\":\"https://ntfy.example.org/g3t?up=1\"}],\"content\":{\"body\":\"$X\"}}}" $B/_matrix/push/v1/notify
c pub "POST /g3t?x=<script> (query of a publish)" -G --data-urlencode "x=$X" -X POST -d ok $B/g3t
c pub "POST /g3t SQL injection in a header" -H "X-Title: 1' OR '1'='1" -d ok $B/g3t
echo "== path forms around rule 10130 (body with <script>; 403 means the body was read)"
c pub "POST /%67%33t (encoded topic)" --path-as-is -d "$X" "$B/%67%33t"
c pub "POST //g3t" --path-as-is -d "$X" "$B//g3t"
c pub "POST /./g3t" --path-as-is -d "$X" "$B/./g3t"
c pub "POST /g3t/" --path-as-is -d "$X" "$B/g3t/"
c pub "POST /g3t;x" --path-as-is -d "$X" "$B/g3t;x"
c pub "POST /v1%2Faccount" --path-as-is -d "$X" "$B/v1%2Faccount"
c pub "POST /g3t%2Fjson" --path-as-is -d "$X" "$B/g3t%2Fjson"
c pub "POST /g3t with X-HTTP-Method-Override: DELETE" -H 'X-HTTP-Method-Override: DELETE' -d "$X" "$B/g3t"
c pub "PUT /v1/x%0A/g3t (encoded line break)" --path-as-is -X PUT -d "$X" "$B/v1/x%0A/g3t"
c adm "DELETE /x%0A/v1/account (encoded line break)" --path-as-is -X DELETE "$B/x%0A/v1/account"
c pub "POST /my%74opic (encoded letter, a topic)" --path-as-is -d "$X" "$B/my%74opic"
```

## Clean-up

CT 9571 destroyed at the end of the test.

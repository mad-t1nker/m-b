# 1) get Indian proxies
curl -s https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/countries/IN/data.txt -o in.txt
# 2) find a live one
while read p; do [ "$(curl -s -x "$p" -m 8 -o /dev/null -w '%{http_code}' https://*.*.gov.in/login)" = 200 ] && echo "OK $p"; done < in.txt

```sh
# Extract items 
cat cms.json | jq '[.items[].data] | map(del(."ca.crt")) | map(select(length > 0))' > data.json


cat data.json | jq -r '.. | strings' data.json | grep -Eo 'https?://[^\"\\s]+' | sort -u > https.txt
cat data.json | jq -r '.. | strings' data.json | grep -Eo 'jdbc:[^\"\\s]+' | sort -u >> https.txt

cat data.json | jq -r '.. | select(type == "string" and test("https?://.+"))' | grep -Eo 'https?://[^\"\\s]+' > https2.txt

cat data.json | jq -r '.. | select(type == "string" and test("https?://.+"))' > https2.txt

jq -r '.. | select(type == "string" and test("https?://.+"))' "data.json" | grep -oE 'https?://[^"]+'  | sort -u  > http.txt
```
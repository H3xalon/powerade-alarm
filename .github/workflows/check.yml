#!/usr/bin/env python3
"""Conservative best-effort public-page scanner. No invented prices."""
import json, re, urllib.request, html
from html.parser import HTMLParser
from datetime import datetime, timezone
from pathlib import Path

SOURCES = [
 ('REWE','https://www.rewe.de/marktseite/preetz/561254/rewe-markt-hufenweg-24/'),
 ('EDEKA','https://www.edeka.de/maerkte/211264/angebote/'),
 ('Netto','https://www.netto-online.de/filialen/preetz/kieler-str-31/7146'),
]
class Text(HTMLParser):
 def __init__(self): super().__init__(); self.parts=[]; self.skip=0
 def handle_starttag(self,tag,attrs):
  if tag in ('script','style','noscript'): self.skip+=1
 def handle_endtag(self,tag):
  if tag in ('script','style','noscript') and self.skip: self.skip-=1
 def handle_data(self,data):
  if not self.skip: self.parts.append(data)

def scan(name,url):
 try:
  req=urllib.request.Request(url,headers={'User-Agent':'PoweradePreetzOfferMonitor/1.0 (personal offer monitoring)'})
  with urllib.request.urlopen(req,timeout=20) as resp:
   content=resp.read(2500000).decode(resp.headers.get_content_charset() or 'utf-8',errors='replace')
  parser=Text(); parser.feed(content)
  text=re.sub(r'\s+',' ',html.unescape(' '.join(parser.parts)))
  matches=list(re.finditer(r'\bpowerade\b',text,re.I))
  if not matches:return {'name':name,'url':url,'status':'none'}
  snippets=[]
  for m in matches[:5]:
   s=text[max(0,m.start()-100):min(len(text),m.end()+160)].strip()
   # Do not treat generic mentions as verified offers
   if re.search(r'\d+[,.]\d{2}\s*€|€\s*\d+[,.]\d{2}',s):snippets.append(s)
  if snippets:return {'name':name,'url':url,'status':'found','snippet':snippets[0][:260]}
  return {'name':name,'url':url,'status':'none'}
 except Exception as e:return {'name':name,'url':url,'status':'error','error':str(e)[:160]}

if __name__=='__main__':
 data={'checked_at':datetime.now(timezone.utc).strftime('%d.%m.%Y %H:%M UTC'),'stores':[scan(*source) for source in SOURCES]}
 Path(__file__).with_name('offers.json').write_text(json.dumps(data,ensure_ascii=False,indent=2),encoding='utf-8')
 print(json.dumps(data,ensure_ascii=False,indent=2))

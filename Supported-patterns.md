Helper supports (including but not limited to) the following patterns:

```
Generic advertisments
JQuery
Google services - Blogger, Maps, Earth, common (excluding YouTube videos - see notes)
Yahoo (including media - see notes)
Vimeo
Facebook (including media and videos - see notes)
Instagram
VK
Mail.ru
OK.ru
Livejournal
Yandex Maps/Bing Maps/2Gis/OpenStreetMap
MSN
IMDB
CDN's - Akamai, LLNWD, other generic CDN's
DailyMotion
Flickr
Tumblr/Tumbr.io
Java downloads
SourceForge
Apple Updates
Software Updates and downloads (excluding antiviruses - see notes)
Most socials
Most heavy images/media, JS, CSS
```

Squid's ACL's included (see README).

**Note 1:** _Netflix / YouTube videos are not supported due to active caching counteraction by these companies_

**Note 2:** _The helper does not require separate rules for each and every video- or media hosting on the Internet, since it has an advanced set of generic patterns_

**Note 3:** _The helper does not support Windows updates and antivirus updates due to the short period of relevance of these data_

**Note 4:** _Supported patterns can be customized at the request of the customer with a support contract_

**Note 5:** _Be careful with ACLs in squid.conf. If forwarding loop occurs, one of worker's threads can eat up RAM/CPU due to direct action architecture. Try to avoid forwarding loops._
# Useful queries
### Searching for what an editor ever did on the World Map

Enter into the searchfield: `author:name@url.org`

Result: At the moment all entries this person is editor of. This are the entries he or she changed as last person. It will be changed to all entries the person worked on when issue #1036 is merged.


https://oerworldmap.org/resource/?sort=dateModified:desc
Liste, neueste Änderung zuerst, alle (anders als Recent Additions, da geht es um die Erstellung, nicht die Änderung!)
 
Events für bestimmten Zeitraum (Daten anpassen):
https://oerworldmap.org/resource/?q=about.startDate:[2017-09-01+TO+2017-09-30]&filter.about.@type=Event
 
Wer hat was wann wo gemacht:
https://oerworldmap.org/log/
 
Orgs ohne Logo: https://oerworldmap.org/resource/?q=_missing_:about.image&filter.about.@type=Organization
 
Orgs in Hamburg ("addressLocality"): https://oerworldmap.org/resource/?q=about.location.address.addressLocality:Hamburg&filter.about.@type=Organization
 
Services mit Description: https://oerworldmap.org/resource/?q=about.description.@value:*+AND+about.description.@language:de&filter.about.@type=Service
 
Projekt ohne Betreiber: https://oerworldmap.org/resource/?q=_missing_:about.agent&filter.about.@type=Action
 
 
https://oerworldmap.org/resource/?q=_missing_:about.agentIn&_missing_about.provides&filter.about.%40type=Organization&filter.about.location.address.addressCountry=DE&filter.about.location.address.addressCountry=AT&filter.about.location.address.addressCountry=CH

https://oerworldmap.org/resource/?q=_missing_:about.agent&filter.about.%40type=Organization&filter.about.location.address.addressCountry=DE&filter.about.location.address.addressCountry=AT&filter.about.location.address.addressCountry=CH
 
https://oerworldmap.org/resource/?q=_missing_:about.agentIn+AND+_missing_:about.provides+AND+_missing_:about.organizerFor+AND+_missing_:about.+AND+_missing_:about.participantIn&filter.about.%40type=Organization&filter.about.location.address.addressCountry=DE#urn:uuid:8fcdad3f-3f7b-48dc-9987-bc8398967145


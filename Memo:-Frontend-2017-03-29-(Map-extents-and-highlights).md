# On initial page load

## Entry page (/)
 - zoom world
 - center user location
 - hightlight none

## List (/resource/?*)
 - zoom fit features extent
 - center center features extent
 - highlight none

## List selection (/resource/?*#urn*)
 - zoom fit features extent
 - center center features extent
 - highlight selected entry
 
## Single entry (/resource/urn*)
 - zoom fit entry
 - center on entry
 - hightlight entry
 
## Country (/country/*)
 - zoom fit country extent
 - center center country extent
 - highlight none
 
## Country selection (/country/*#urn*)
 - zoom fit country extent
 - center center country extent
 - highlight selected entry
 
# On page transition
 - no zoom or center
 - highlight as on initial page load
 - IDEA: zoom out to extent of all listed resources if fragment not in viewport

## * to Country
 - zoom fit country extent
 - center center country extent
 - highlight none
# radio-epg-xml

The program guide of Australian radio stations, as one [XMLTV](https://wiki.xmltv.org/index.php/XMLTVFormat) file:

```text
https://raw.githubusercontent.com/felipehertzer/radio-epg-xml/main/epg.xml.gz
```

A daily job reads the stations' own schedules and replaces the file, so don't edit it by hand. Each push checks that
the file opens and lists both channels and programs.

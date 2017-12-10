Each law has a defined URL with an ID. For example:  
http://www.japaneselawtranslation.go.jp/law/detail/?id=2979&vm=04&re=01&new=1

|Key   | Description       |
|------|-------------------|
|id    |int                |
|vm    |version?           |
|re    |revision?          |
|new   |retrieve newest?   |


@klosk notes that the IDs start from 5

This is a direct download link:  
http://www.japaneselawtranslation.go.jp/law/detail_download/?ff=06&id=2979&x=30&y=12

|Key   | Description                               |
|------|-------------------------------------------|
|ff    |[file format (defined below)](#file-formats). requires int  |
|id    |id of law                                  |
|x     |unknown. Any value works                   |
|y     |unknown. Any value works                   |

### File Formats

| Val | Type        |
|-----|-------------|
|01   |Japanese XML |
|06   |English XML  |
|02   |Japanese TXT (SHIFT JIS) |
|03   |Japanese TXT (UTF-8) |
|04   |Japanese PDF |
|05   |Japanese DOC |
|06   |English XML  |
|07   |English TXT (SHIFT JIS) |
|08   |English TXT  (UTF-8) |
|09   |English PDF  |
|10   |English DOC  |
|12   |Alternating Japanese-English TXT (SHIFT JIS  |
|13   |Alternating Japanese-English TXT (UTF-8) |
|14   |Alternating Japanese-English PDF  |
|15   |Alternating Japanese-English DOC  |


## Headers

XML Download headers:
```
{
    'Date': 'Sun, 10 Dec 2017 02:39:22 GMT',
    'Set-Cookie': 'CAKEPHP=XXXXXXXXXXXX; expires=Sun, 17 Dec 2017 02:01:22 GMT; path=/',
    'P3P': 'CP="NOI ADM DEV PSAi COM NAV OUR OTRo STP IND DEM"',
    'pragma': 'cache',
    'cache-control': 'public, must-revalidate, max-age=0',
    'accept-ranges': 'bytes',
    'x-sent-by': 'PEAR::HTTP::Download',
    'content-disposition': 'attachment; filename="s22Aa000490101ja1.0_h16A147.xml"',
    'content-length': '156112',
    'Keep-Alive': 'timeout=5, max=100',
    'Connection': 'Keep-Alive',
    'Content-Type': 'application/x-octetstream'
}
```

## Licensing

According to the [Terms of Use](http://www.japaneselawtranslation.go.jp/index/terms_of_use/) we can copy, modify and transmit to the public freely the content published.
> 5) Other  
> c. These Terms of Use are interchangeable with the conditions for permissible copyright use under Creative Commons License: Attribution 4.0 International ("CC BY 4.0"). This means that Site Content to which these Terms of Use apply may also be used in accordance with CC BY 4.0.


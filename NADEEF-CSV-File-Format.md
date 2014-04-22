#### CSV Grammar
```
File       -> Header <line separator> Body
Header     -> Column <comma> Column*
Column     -> columnName <space> Type
Type       -> [VARCHAR|TEXT|INT|REAL]
Body       -> Tuple <line separator> Tuple*
Tuple      -> Value <comma> Value*
```

### Reference
* (RFC 4180)<http://tools.ietf.org/html/rfc4180>
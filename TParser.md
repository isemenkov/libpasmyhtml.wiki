### Table of contents

  * [About](#about)
  * [Create](#create)
      * [myhtml_options_t](#myhtml_options_t)
      * [myencoding_t](#myencoding_t)
      * [myhtml_tree_parse_flags_t](#myhtml_tree_parse_flags_t)
  * [Parse](#parse)
      * [TDocumentParseFrom](#tdocumentparsefrom)
  * [HasErrors](#haserrors)
  * [Error](#error)

### About

It is delphi and object pascal bindings and wrapper around [MyHTML library](https://github.com/lexborisov/myhtml). MyHTML is a fast HTML 5 Parser using Threads.

```pascal
TParser = class
```



### Create

A new parser can be created by call its constructor. 

```pascal
constructor Create(
  AParserOptions: myhtml_options_t = MyHTML_OPTIONS_PARSE_MODE_SEPARATELY;
  AEncoding: myencoding_t = MyENCODING_UTF_8;
  AThreadCount: Int64 = 1;
  AQueueSize: Int64 = 4096;
  AFlags: myhtml_tree_parse_flags_t = MyHTML_TREE_PARSE_FLAGS_CLEAN);
```

`AParserOptions` is one of [myhtml_options_t](#myhtml_options_t) value.

`AEncoding` is html document [encode type](#myencoding_t).

`AThreadCount` number of parser threads.

`AQueueSize` number of max tag queue buffer size.

`AFlags` is on of [myhtml_tree_parse_flag_t](#myhtml_tree_parse_flag_t).

#### myhtml_options_t

```pascal
myhtml_options_t = (
```

```pascal
  MyHTML_OPTIONS_DEFAULT = $0000,
```

```pascal
  MyHTML_OPTIONS_PARSE_MODE_SINGLE = $0001,
```

```pascal
  MyHTML_OPTIONS_PARSE_MODE_ALL_IN_ONE = $0002,
```

```pascal
  MyHTML_OPTIONS_PARSE_MODE_SEPARATELY = $0004
```

```pascal
);
```

#### myencoding_t

```pascal
myencoding_t = (
```

```pascal
  MyENCODING_DEFAULT = $0000,
```

```pascal
  MyENCODING_UTF_8 = $0000,
```

```pascal
  MyENCODING_NOT_DETERMINED = $0002,
```

```pascal
  MyENCODING_UTF_16LE = $0004,
```

```pascal
  MyENCODING_UTF_16BE = $0005,
```

```pascal
  MyENCODING_X_USER_DEFINED = $0006,
```

```pascal
  MyENCODING_BIG5 = $0007,
```

```pascal
  MyENCODING_EUC_JP = $0008,
```

```pascal
  MyENCODING_EUC_KR = $0009,
```

```pascal
  MyENCODING_GB18030 = $000a,
```

```pascal
  MyENCODING_GBK = $000b,
```

```pascal
  MyENCODING_IBM866 = $000c,
```

```pascal
  MyENCODING_ISO_2022_JP = $000d,
```

```pasca
  MyENCODING_ISO_8859_10 = $000e,
```

```pascal
  MyENCODING_ISO_8859_13 = $000f,
```

```pascal
  MyENCODING_ISO_8859_14 = $0010,
```

```pascal
  MyENCODING_ISO_8859_15 = $0011,
```

```pascal
  MyENCODING_ISO_8859_16 = $0012,
```

```pascal
  MyENCODING_ISO_8859_2 = $0013,
```

```pascal
  MyENCODING_ISO_8859_3 = $0014,
```

```pascal
  MyENCODING_ISO_8859_4 = $0015,
```

```pascal
  MyENCODING_ISO_8859_5 = $0016,
```

```pascal
  MyENCODING_ISO_8859_6 = $0017,
```

```pascal
  MyENCODING_ISO_8859_7 = $0018,
```

```pascal
  MyENCODING_ISO_8859_8 = $0019,
```

```pascal
  MyENCODING_ISO_8859_8_I = $001a,
```

```pascal
  MyENCODING_KOI8_R = $001b,
```

```pascal
  MyENCODING_KOI8_U = $001c,
```

```pascal
  MyENCODING_MACINTOSH = $001d,
```

```pascal
  MyENCODING_SHIFT_JIS = $001e,
```

```pascal
  MyENCODING_WINDOWS_1250 = $001f,
```

```pascal
  MyENCODING_WINDOWS_1251 = $0020,
```

```pascal
  MyENCODING_WINDOWS_1252 = $0021,
```

```pascal
  MyENCODING_WINDOWS_1253 = $0022,
```

```pascal
  MyENCODING_WINDOWS_1254 = $0023,
```

```pascal
  MyENCODING_WINDOWS_1255 = $0024,
```

```pascal
  MyENCODING_WINDOWS_1256 = $0025,
```

```pascal
  MyENCODING_WINDOWS_1257 = $0026,
```

```pascal
  MyENCODING_WINDOWS_1258 = $0027,
```

```pascal
  MyENCODING_WINDOWS_874 = $0028,
```

```pascal
  MyENCODING_X_MAC_CYRILLIC = $0029,
```

```pascal
);
```

#### myhtml_tree_parse_flags_t

```pascal
myhtml_tree_parse_flags_t = (
```

```pascal
  MyHTML_TREE_PARSE_FLAGS_CLEAN = $0000,
```

```pascal
  MyHTML_TREE_PARSE_FLAGS_WITHOUT_BUILD_TREE = $0001,
```

```pascal
  MyHTML_TREE_PARSE_FLAGS_WITHOUT_PROCESS_TOKEN = $0003,
```

```pascal
  MyHTML_TREE_PARSE_FLAGS_SKIP_WHITESPACE_TOKEN = $0004,
```

```pascal
  MyHTML_TREE_PARSE_FLAGS_WITHOUT_DOCTYPE_IN_TREE = $0008
```

```pascal
);
```

###### Example

```pascal
uses
  pasmyhtml;

var
  parser : TParser;
  
begin
  parser := TParser.Create(MyHTML_OPTIONS_PARSE_MODE_SEPARATELY,
    MyENCODING_UTF_8, 1, 4096, MyHTML_TREE_PARSE_FLAGS_CLEAN);
    
  FreeAndNil(parser);  
end;
```



### Parse

Parse html document. Function return [TTagNode](https://github.com/isemenkov/libpasmyhtml/TTagNode) object.

```pascal
function Parse (AHTML : string; AParseFrom : TDocumentParseFrom =
  DOCUMENT_HTML) : TTagNode;
```

`AParseFrom` is [point](#tdocumentparsefrom) from where start parse the document.

###### Example

```pascal
uses
  pasmyhtml;

const
  HtmlPage =
    '<!doctype html>'                                             + sLineBreak +
    '<html lang="en">'                                            + sLineBreak +
      '<head>'                                                    + sLineBreak +
        '<meta charset="utf-8">'                                  + sLineBreak +
        '<meta name="viewport" content="width=device-width, '     +
          'initial-scale=1.0">'                                   + sLineBreak +
        '<title>HTML5 Test Page</title>'                          + sLineBreak +
      '</head>'                                                   + sLineBreak +
      '<body>'                                                    + sLineBreak +
        '<header class="header">'                                 + sLineBreak +
        '</header>'                                               + sLineBreak +
      '</body>'	                                                  + sLineBreak +
    '</html>';  

var
  parser : TParser;
  node : TParser.TTagNode;
  
begin
  parser := TParser.Create(MyHTML_OPTIONS_PARSE_MODE_SEPARATELY,
    MyENCODING_UTF_8, 1, 4096, MyHTML_TREE_PARSE_FLAGS_CLEAN);
  node := parser.Parse(HtmlPage, DOCUMENT_BODY);  
    
  FreeAndNil(parser);  
end;
```

#### TDocumentParseFrom

Start parse document from the next element.

```pascal
TDocumentParseFrom = ( 
```

```pascal
  DOCUMENT_ROOT, { Start parse from document root }
```

```pascal
  DOCUMENT_HTML, { Start parse from HTML tag element }
```

```pascal
  DOCUMENT_HEAD, { Start parse from HEAD tag element }
```

```pascal
  DOCUMENT_BODY  { Start parse from BODY tag element }
```

```pascal
);
```



### HasErrors

Return true if parser has errors.

```pascal
function HasErrors : Boolean;
```

###### Example

```pascal
uses
  pasmyhtml;

const
  HtmlPage =
    '<!doctype html>'                                             + sLineBreak +
    '<html lang="en">'                                            + sLineBreak +
      '<head>'                                                    + sLineBreak +
        '<meta charset="utf-8">'                                  + sLineBreak +
        '<meta name="viewport" content="width=device-width, '     +
          'initial-scale=1.0">'                                   + sLineBreak +
        '<title>HTML5 Test Page</title>'                          + sLineBreak +
      '</head>'                                                   + sLineBreak +
      '<body>'                                                    + sLineBreak +
        '<header class="header">'                                 + sLineBreak +
        '</header>'                                               + sLineBreak +
      '</body>'	                                                  + sLineBreak +
    '</html>';  

var
  parser : TParser;
  node : TParser.TTagNode;
  
begin
  parser := TParser.Create(MyHTML_OPTIONS_PARSE_MODE_SEPARATELY,
    MyENCODING_UTF_8, 1, 4096, MyHTML_TREE_PARSE_FLAGS_CLEAN);
  node := parser.Parse(HtmlPage, DOCUMENT_BODY);  
  
  if parser.HasErrors then
    ;
  
  FreeAndNil(parser);  
end;
```



### Error

Return error message if it is, or empty string.

```pascal
function Error : string;
```

###### Example

```pascal
uses
  pasmyhtml;

const
  HtmlPage =
    '<!doctype html>'                                             + sLineBreak +
    '<html lang="en">'                                            + sLineBreak +
      '<head>'                                                    + sLineBreak +
        '<meta charset="utf-8">'                                  + sLineBreak +
        '<meta name="viewport" content="width=device-width, '     +
          'initial-scale=1.0">'                                   + sLineBreak +
        '<title>HTML5 Test Page</title>'                          + sLineBreak +
      '</head>'                                                   + sLineBreak +
      '<body>'                                                    + sLineBreak +
        '<header class="header">'                                 + sLineBreak +
        '</header>'                                               + sLineBreak +
      '</body>'	                                                  + sLineBreak +
    '</html>';  

var
  parser : TParser;
  node : TParser.TTagNode;
  
begin
  parser := TParser.Create(MyHTML_OPTIONS_PARSE_MODE_SEPARATELY,
    MyENCODING_UTF_8, 1, 4096, MyHTML_TREE_PARSE_FLAGS_CLEAN);
  node := parser.Parse(HtmlPage, DOCUMENT_BODY);  
  
  if parser.HasErrors then
    writeln(parser.Error)
  
  FreeAndNil(parser);  
end;
```






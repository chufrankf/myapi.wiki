<h3>Test Platform</h3>
OS:Mac OS X
JVM:Oracle Corporation 1.8.0_192
CPU:null os-arch:null
Cores (incl HT):8

<h3>Disclaimer</h3>

This test focusses on en/decoding of a cyclefree data structure, but the featureset of the libraries compared differs a lot:
<ul><li>some serializers support cycle detection/object sharing others just write non-cyclic tree structures</li>
<li>some include full metadata in serialized output, some don't</li>
<li>some are cross platform, some are language specific</li>
<li>some are text based, some are binary,</li>
<li>some support versioning forward/backward, both, some don't</li></ul>

(See "ToolBehavior":wiki/ToolBehavior)
Other test data will yield different results (e.g. adding a non ascii char to every string :-) ). However the results give a raw estimation of library performance.


<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:254,499,430,589,602,994,750,568,711,744,847,898,883,942,943,1363,890,1501|459,665,763,723,793,501,818,1040,1004,1106,1133,1192,1230,1215,1224,863,1351,810&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2311&chxr=1,0,2311&chxt=y,x&chxl=0:|thrift|json-col%2Fjackson%2Fdatabind|thrift-compact|cbor%2Fjackson%2Bafterburner%2Fdatabind|smile%2Fjackson%2Bafterburner%2Fdatabind|msgpack%2Fdatabind|protobuf%2Fjackson%2Bafterburner%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|kryo-auto-flat|json%2Fdsl-json%2Fdatabind|json-array%2Ffastjson%2Fdatabind|protobuf|fst-flat-pre|kryo-registered-flat|protostuff|json-array%2Fdsl-json%2Fdatabind|colfer'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:138,150,152,153,152,151,151,152,165,168,168,183,171,187,187,331,248,201|80,86,89,89,90,91,91,91,87,86,87,91,113,109,109,9,93,151&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,352&chxr=1,0,352&chxt=y,x&chxl=0:|thrift|smile%2Fjackson%2Fdatabind|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|json-array%2Fdsl-json%2Fdatabind|json-array%2Ffastjson%2Fdatabind|kryo-auto-flat|smile-col%2Fjackson%2Fdatabind|fst-flat-pre|cbor-col%2Fjackson%2Fdatabind|thrift-compact|protobuf%2Fjackson%2Fdatabind|protobuf%2Fjackson%2Bafterburner%2Fdatabind|protobuf|protostuff|colfer|msgpack%2Fdatabind|kryo-registered-flat'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
colfer                                 48     254     460     713    241   152
json-array/dsl-json/databind           59     499     664    1164    296   187
protostuff                             76     430     763    1193    242   153
kryo-registered-flat                   59     589     723    1312    218   138
fst-flat-pre                           63     602     792    1395    254   168
protobuf                              293     994     501    1495    242   152
json-array/fastjson/databind           61     750     818    1568    284   171
json/dsl-json/databind                 61     568    1040    1608    488   271
kryo-auto-flat                         61     711    1004    1715    274   183
smile-col/jackson/databind             59     744    1106    1850    255   168
cbor-col/jackson/databind              60     847    1134    1980    252   165
protobuf/jackson+afterburner/databind     63     898    1192    2090    242   151
msgpack/databind                       59     883    1230    2113    236   150
smile/jackson+afterburner/databind     58     942    1216    2157    355   259
cbor/jackson+afterburner/databind      59     943    1224    2167    398   251
thrift-compact                         86    1363     864    2226    243   152
json-col/jackson/databind              58     890    1351    2241    296   187
thrift                                 85    1501     811    2311    352   201
flatbuffers                            60    1628     966    2595    424   234
protobuf/jackson/databind              59    1085    1530    2615    242   151
json/jackson+afterburner/databind      60    1121    1518    2639    488   271
json/fastjson/databind                 60    1237    1403    2640    489   271
smile/jackson/databind                 61    1150    1556    2706    341   248
cbor/jackson/databind                  60    1166    1645    2811    398   251
capnproto                              58    1864    1085    2948    400   210
json/jackson-jr/databind               60    1368    1851    3218    471   263
json/protostuff-runtime                60    1424    1828    3253    472   252
json/jackson/databind                  58    1330    2170    3499    488   271
xml/jackson/databind                   60    2546    4596    7141    686   296
json/gson/databind                     58    4481    3667    8148    489   268
xml/xstream+c                          59    4975   11840   16814    490   253
json/javax-tree/glassfish            1321    8059   11705   19764    488   273
xml/exi-manual                         60   11637   11352   22989    340   331
java-built-in                          59    5258   26596   31853    892   520
json/protobuf                         295    7073   50840   57913    500   262
json/json-lib/databind                 58   25223   77449  102672    488   273
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x314&chd=t:695,842,1514,1582,1807,2936,3360,6298,5739,4201,11431,5298,5866,9293,4971|774,845,1162,1441,1644,2184,4549,7237,11601,18526,19211,26005,26211,24923,160122&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,165093&chxr=1,0,165093&chxt=y,x&chxl=0:|xml%2FJAXB|jboss-marshalling-serial|stephenerialization|java-built-in-serializer|json%2Fflexjson%2Fdatabind|jboss-marshalling-river|xml%2FJAXB%2Faalto|jboss-serialization|hessian|jboss-marshalling-river-ct|fst|kryo-auto|kryo-registered|protostuff-graph-runtime|protostuff-graph'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x314&chd=t:149,153,154,195,203,208,319,282,407,327,338,503,520,587,522|87,89,90,97,98,111,185,224,290,378,384,356,372,348,574&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1096&chxr=1,0,1096&chxt=y,x&chxl=0:|stephenerialization|jboss-serialization|java-built-in-serializer|jboss-marshalling-serial|xml%2FJAXB|xml%2FJAXB%2Faalto|jboss-marshalling-river|json%2Fflexjson%2Fdatabind|hessian|fst|jboss-marshalling-river-ct|kryo-auto|protostuff-graph-runtime|protostuff-graph|kryo-registered'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff-graph                       77     695     775    1469    242   153
protostuff-graph-runtime               61     842     845    1687    244   154
kryo-registered                        63    1514    1162    2676    236   149
kryo-auto                              59    1582    1441    3023    292   195
fst                                    62    1807    1644    3451    319   208
jboss-marshalling-river-ct             62    2936    2185    5120    301   203
hessian                                58    3360    4550    7909    504   319
jboss-serialization                    63    6298    7238   13535    935   587
xml/JAXB/aalto                         59    5739   11601   17340    705   327
jboss-marshalling-river                62    4201   18526   22727    697   407
json/flexjson/databind                 58   11431   19211   30642    506   282
java-built-in-serializer               60    5298   26005   31303    892   520
stephenerialization                    58    5866   26211   32077   1096   522
jboss-marshalling-serial               60    9293   24923   34216    859   503
xml/JAXB                               61    4971  160122  165093    722   338
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x234&chd=t:254,403,599,994,883,1363,1501,1628,1166,1864,3360|459,747,750,501,1230,863,810,967,1645,1084,4549&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,7909&chxr=1,0,7909&chxt=y,x&chxl=0:|hessian|capnproto|cbor%2Fjackson%2Fdatabind|flatbuffers|thrift|thrift-compact|msgpack%2Fdatabind|protobuf|protobuf%2Fprotostuff-runtime|protobuf%2Fprotostuff|colfer'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x234&chd=t:150,152,152,152,152,153,201,251,210,234,319|86,89,90,90,91,91,151,147,190,190,185&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,504&chxr=1,0,504&chxt=y,x&chxl=0:|hessian|flatbuffers|capnproto|cbor%2Fjackson%2Fdatabind|thrift|protobuf%2Fprotostuff-runtime|thrift-compact|protobuf|protobuf%2Fprotostuff|colfer|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
colfer                                 48     254     460     713    241   152
protobuf/protostuff                    76     403     747    1150    242   152
protobuf/protostuff-runtime            58     599     749    1349    244   153
protobuf                              293     994     501    1495    242   152
msgpack/databind                       59     883    1230    2113    236   150
thrift-compact                         86    1363     864    2226    243   152
thrift                                 85    1501     811    2311    352   201
flatbuffers                            60    1628     966    2595    424   234
cbor/jackson/databind                  60    1166    1645    2811    398   251
capnproto                              58    1864    1085    2948    400   210
hessian                                58    3360    4550    7909    504   319
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:499,750,568,744,847,890,1237,1368,1424,1330,2546,4481,4975,5739,8059,11637,11431,7073|665,818,1040,1106,1133,1351,1403,1850,1829,2169,4595,3667,11839,11601,11705,11352,19211,50840&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,57913&chxr=1,0,57913&chxt=y,x&chxl=0:|json%2Fprotobuf|json%2Fflexjson%2Fdatabind|xml%2Fexi-manual|json%2Fjavax-tree%2Fglassfish|xml%2FJAXB%2Faalto|xml%2Fxstream%2Bc|json%2Fgson%2Fdatabind|xml%2Fjackson%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|json%2Ffastjson%2Fdatabind|json-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|json%2Fdsl-json%2Fdatabind|json-array%2Ffastjson%2Fdatabind|json-array%2Fdsl-json%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:165,168,171,187,187,331,263,252,271,271,273,273,271,268,253,262,282,296|87,87,113,109,109,9,208,220,217,217,215,215,218,221,237,238,224,390&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,686&chxr=1,0,686&chxt=y,x&chxl=0:|xml%2Fjackson%2Fdatabind|json%2Fflexjson%2Fdatabind|json%2Fprotobuf|xml%2Fxstream%2Bc|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fjavax-tree%2Fglassfish|json%2Fjackson%2Fdatabind|json%2Fdsl-json%2Fdatabind|json%2Fprotostuff-runtime|json%2Fjackson-jr%2Fdatabind|xml%2Fexi-manual|json-col%2Fjackson%2Fdatabind|json-array%2Fdsl-json%2Fdatabind|json-array%2Ffastjson%2Fdatabind|smile-col%2Fjackson%2Fdatabind|cbor-col%2Fjackson%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
json-array/dsl-json/databind           59     499     664    1164    296   187
json-array/fastjson/databind           61     750     818    1568    284   171
json/dsl-json/databind                 61     568    1040    1608    488   271
smile-col/jackson/databind             59     744    1106    1850    255   168
cbor-col/jackson/databind              60     847    1134    1980    252   165
json-col/jackson/databind              58     890    1351    2241    296   187
json/fastjson/databind                 60    1237    1403    2640    489   271
json/jackson-jr/databind               60    1368    1851    3218    471   263
json/protostuff-runtime                60    1424    1828    3253    472   252
json/jackson/databind                  58    1330    2170    3499    488   271
xml/jackson/databind                   60    2546    4596    7141    686   296
json/gson/databind                     58    4481    3667    8148    489   268
xml/xstream+c                          59    4975   11840   16814    490   253
xml/JAXB/aalto                         59    5739   11601   17340    705   327
json/javax-tree/glassfish            1321    8059   11705   19764    488   273
xml/exi-manual                         60   11637   11352   22989    340   331
json/flexjson/databind                 58   11431   19211   30642    506   282
json/protobuf                         295    7073   50840   57913    500   262
json/json-lib/databind                 58   25223   77449  102672    488   273
xml/JAXB                               61    4971  160122  165093    722   338
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:391,404,641,554,729,837,887,885,815,924,1075,1493,1162,1893,1832,1874,2445,2984|568,756,576,736,714,655,668,1050,1123,1205,1355,1239,1646,1049,1414,2500,3820,3287&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,6271&chxr=1,0,6271&chxt=y,x&chxl=0:|json%2Fgson%2Fmanual|xml%2Fwoodstox-manual|xml%2Faalto-manual|avro-specific|avro-generic|json%2Fprotostuff-manual|jboss-marshalling-river-ct-manual|json%2Fjackson%2Fmanual|msgpack%2Fmanual|cbor%2Fjackson%2Fmanual|smile%2Fjackson%2Fmanual|wobly-compact|wobly|java-manual|kryo-opt|datakernel|protostuff-manual|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:133,135,136,136,137,143,150,153,155,151,171,252,271,290,245,242,262,262|78,80,88,88,91,85,86,89,99,107,121,92,77,90,144,210,209,209&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,471&chxr=1,0,471&chxt=y,x&chxl=0:|json%2Fgson%2Fmanual|json%2Fjackson%2Fmanual|json%2Fprotostuff-manual|cbor%2Fjackson%2Fmanual|xml%2Ffastinfo-manual|xml%2Fxstream%2Bc-fastinfo|smile%2Fjackson%2Fmanual|jboss-marshalling-river-ct-manual|java-manual|wobly|protostuff-manual|msgpack%2Fmanual|wobly-compact|datakernel|avro-specific|avro-generic|kryo-opt|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                            68     391     568     959    211   133
protostuff-manual                      59     404     756    1160    242   153
datakernel                             61     641     576    1217    228   137
kryo-opt                               61     554     736    1290    215   135
java-manual                            60     729     714    1443    258   151
wobly                                  40     837     655    1492    254   155
wobly-compact                          39     887     668    1555    228   143
smile/jackson/manual                   69     885    1049    1935    344   252
cbor/jackson/manual                    60     815    1123    1938    389   245
msgpack/manual                         59     924    1205    2129    236   150
json/jackson/manual                    58    1075    1355    2430    471   262
jboss-marshalling-river-ct-manual      60    1493    1239    2732    292   171
json/protostuff-manual                 64    1162    1646    2808    452   242
avro-generic                          348    1893    1049    2942    224   136
avro-specific                          92    1832    1415    3246    224   136
xml/aalto-manual                       60    1874    2499    4374    656   314
xml/woodstox-manual                    62    2445    3820    6265    656   314
json/gson/manual                       59    2984    3287    6271    471   262
jboss-marshalling-river-manual         62    1823    5012    6836    486   244
json/json-smart/manual-tree            59    4806    3859    8665    498   274
json/gson/manual-tree                  59    4543    4733    9276    488   268
bson/mongodb/manual                    61    2613    7768   10381    498   286
xml/fastinfo-manual                    58    6321    4432   10753    380   290
xml/xstream+c-aalto                    60    3470    7444   10914    528   282
xml/javolution/manual                  60    4469    6690   11159    507   273
xml/xstream+c-fastinfo                 67    6013    6075   12088    348   271
xml/xstream+c-woodstox                 60    4044    8604   12648    528   282
json/svenson/databind                  60    3811   10502   14313    501   271
json/json.simple/manual                60    6399    8094   14493    498   274
json/org.json/manual-tree              60    6803    8295   15097    488   268
json/javax-stream/glassfish            60    5750   10273   16024    471   262
json/jsonij/manual-jpath               62   21532    9812   31344    484   263
json/argo/manual-tree                  61   63747   14064   77811    488   273
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:391,430,602,620,883,924,945,1807|568,763,793,777,1230,1205,1422,1644&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,3451&chxr=1,0,3451&chxt=y,x&chxl=0:|fst|fst-flat|msgpack%2Fmanual|msgpack%2Fdatabind|protostuff-runtime|fst-flat-pre|protostuff|kryo-manual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:133,150,150,153,154,168,207,208|78,86,86,89,90,86,110,111&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,319&chxr=1,0,319&chxt=y,x&chxl=0:|fst|fst-flat|fst-flat-pre|protostuff-runtime|protostuff|msgpack%2Fmanual|msgpack%2Fdatabind|kryo-manual'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-manual                            68     391     568     959    211   133
protostuff                             76     430     763    1193    242   153
fst-flat-pre                           63     602     792    1395    254   168
protostuff-runtime                     60     620     777    1397    244   154
msgpack/databind                       59     883    1230    2113    236   150
msgpack/manual                         59     924    1205    2129    236   150
fst-flat                               62     945    1422    2367    317   207
fst                                    62    1807    1644    3451    319   208
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
colfer                                 48     254     460     713    241   152
kryo-manual                            68     391     568     959    211   133
protobuf/protostuff                    76     403     747    1150    242   152
protostuff-manual                      59     404     756    1160    242   153
json-array/dsl-json/databind           59     499     664    1164    296   187
protostuff                             76     430     763    1193    242   153
datakernel                             61     641     576    1217    228   137
kryo-opt                               61     554     736    1290    215   135
kryo-registered-flat                   59     589     723    1312    218   138
protobuf/protostuff-runtime            58     599     749    1349    244   153
fst-flat-pre                           63     602     792    1395    254   168
protostuff-runtime                     60     620     777    1397    244   154
java-manual                            60     729     714    1443    258   151
protostuff-graph                       77     695     775    1469    242   153
wobly                                  40     837     655    1492    254   155
protobuf                              293     994     501    1495    242   152
wobly-compact                          39     887     668    1555    228   143
json-array/fastjson/databind           61     750     818    1568    284   171
json/dsl-json/databind                 61     568    1040    1608    488   271
protostuff-graph-runtime               61     842     845    1687    244   154
kryo-auto-flat                         61     711    1004    1715    274   183
smile-col/jackson/databind             59     744    1106    1850    255   168
smile/jackson/manual                   69     885    1049    1935    344   252
cbor/jackson/manual                    60     815    1123    1938    389   245
cbor-col/jackson/databind              60     847    1134    1980    252   165
protobuf/jackson+afterburner/databind     63     898    1192    2090    242   151
msgpack/databind                       59     883    1230    2113    236   150
msgpack/manual                         59     924    1205    2129    236   150
smile/jackson+afterburner/databind     58     942    1216    2157    355   259
cbor/jackson+afterburner/databind      59     943    1224    2167    398   251
thrift-compact                         86    1363     864    2226    243   152
json-col/jackson/databind              58     890    1351    2241    296   187
thrift                                 85    1501     811    2311    352   201
fst-flat                               62     945    1422    2367    317   207
json/jackson/manual                    58    1075    1355    2430    471   262
flatbuffers                            60    1628     966    2595    424   234
protobuf/jackson/databind              59    1085    1530    2615    242   151
json/jackson+afterburner/databind      60    1121    1518    2639    488   271
json/fastjson/databind                 60    1237    1403    2640    489   271
kryo-registered                        63    1514    1162    2676    236   149
smile/jackson/databind                 61    1150    1556    2706    341   248
jboss-marshalling-river-ct-manual      60    1493    1239    2732    292   171
json/protostuff-manual                 64    1162    1646    2808    452   242
cbor/jackson/databind                  60    1166    1645    2811    398   251
avro-generic                          348    1893    1049    2942    224   136
capnproto                              58    1864    1085    2948    400   210
kryo-auto                              59    1582    1441    3023    292   195
json/jackson-jr/databind               60    1368    1851    3218    471   263
avro-specific                          92    1832    1415    3246    224   136
json/protostuff-runtime                60    1424    1828    3253    472   252
fst                                    62    1807    1644    3451    319   208
json/jackson/databind                  58    1330    2170    3499    488   271
xml/aalto-manual                       60    1874    2499    4374    656   314
jboss-marshalling-river-ct             62    2936    2185    5120    301   203
xml/woodstox-manual                    62    2445    3820    6265    656   314
json/gson/manual                       59    2984    3287    6271    471   262
jboss-marshalling-river-manual         62    1823    5012    6836    486   244
xml/jackson/databind                   60    2546    4596    7141    686   296
hessian                                58    3360    4550    7909    504   319
json/gson/databind                     58    4481    3667    8148    489   268
json/json-smart/manual-tree            59    4806    3859    8665    498   274
json/gson/manual-tree                  59    4543    4733    9276    488   268
bson/mongodb/manual                    61    2613    7768   10381    498   286
xml/fastinfo-manual                    58    6321    4432   10753    380   290
xml/xstream+c-aalto                    60    3470    7444   10914    528   282
xml/javolution/manual                  60    4469    6690   11159    507   273
xml/xstream+c-fastinfo                 67    6013    6075   12088    348   271
xml/xstream+c-woodstox                 60    4044    8604   12648    528   282
jboss-serialization                    63    6298    7238   13535    935   587
json/svenson/databind                  60    3811   10502   14313    501   271
json/json.simple/manual                60    6399    8094   14493    498   274
json/org.json/manual-tree              60    6803    8295   15097    488   268
json/javax-stream/glassfish            60    5750   10273   16024    471   262
xml/xstream+c                          59    4975   11840   16814    490   253
xml/JAXB/aalto                         59    5739   11601   17340    705   327
json/javax-tree/glassfish            1321    8059   11705   19764    488   273
jboss-marshalling-river                62    4201   18526   22727    697   407
xml/exi-manual                         60   11637   11352   22989    340   331
json/flexjson/databind                 58   11431   19211   30642    506   282
java-built-in-serializer               60    5298   26005   31303    892   520
json/jsonij/manual-jpath               62   21532    9812   31344    484   263
java-built-in                          59    5258   26596   31853    892   520
stephenerialization                    58    5866   26211   32077   1096   522
jboss-marshalling-serial               60    9293   24923   34216    859   503
json/protobuf                         295    7073   50840   57913    500   262
json/argo/manual-tree                  61   63747   14064   77811    488   273
json/json-lib/databind                 58   25223   77449  102672    488   273
xml/JAXB                               61    4971  160122  165093    722   338
</pre>



<pre>                                   Effort          Format         Structure  Misc
colfer                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] generated code                                           
kryo-manual                        MANUAL_OPT      BINARY         FLAT_TREE  [] complete manual optimization                             
protobuf/protostuff                CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] protobuf + generated code                                
protostuff-manual                  MANUAL_OPT      BINARY         FLAT_TREE  [] manual                                                   
json-array/dsl-json/databind       CLASSES_KNOWN   JSON           FLAT_TREE  [] JSON array format - all properties without names.        
protostuff                         CLASSES_KNOWN   BINARY         FLAT_TREE  [] generated code                                           
datakernel                         MANUAL_OPT      BINARY         FLAT_TREE  [] manually optimized                                       
kryo-opt                           MANUAL_OPT      BINARY         FLAT_TREE  [] manual optimization                                      
kryo-registered-flat               CLASSES_KNOWN   BINARY         FLAT_TREE  [] class registration, no references (typical usage)        
protobuf/protostuff-runtime        ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  [] protobuf + reflection                                    
fst-flat-pre                       CLASSES_KNOWN   BINARY         FLAT_TREE  [] fst in unshared mode with preregistered classes          
protostuff-runtime                 ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] reflection                                               
java-manual                        MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protostuff-graph                   CLASSES_KNOWN   BINARY         FULL_GRAPH [] graph + generated code                                   
wobly                              MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
wobly-compact                      MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
json-array/fastjson/databind       ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/dsl-json/databind             CLASSES_KNOWN   JSON           FLAT_TREE  [] Serializes all properties with exact names.              
protostuff-graph-runtime           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] graph + reflection                                       
kryo-auto-flat                     ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] no class registration, no references                     
smile-col/jackson/databind         ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
smile/jackson/manual               MANUAL_OPT      BINARY         FLAT_TREE  []                                                          
cbor/jackson/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
cbor-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
protobuf/jackson+afterburner/databind CLASSES_KNOWN   BINARY         FLAT_TREE  []                                                          
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
msgpack/manual                     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
smile/jackson+afterburner/databind ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
cbor/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
json-col/jackson/databind          ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] uses positional (column) layout to eliminate use of names
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
fst-flat                           ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] fst default, but unshared mode                           
json/jackson/manual                MANUAL_OPT      JSON           FLAT_TREE  []                                                          
flatbuffers                        CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
protobuf/jackson/databind          CLASSES_KNOWN   BINARY         FLAT_TREE  []                                                          
json/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
json/fastjson/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
kryo-registered                    CLASSES_KNOWN   BINARY         FULL_GRAPH [] class registration, references (typical usage)           
smile/jackson/databind             ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
jboss-marshalling-river-ct-manual  MANUAL_OPT      BINARY         FULL_GRAPH [] full graph preregistered classes, manual optimization    
json/protostuff-manual             MANUAL_OPT      JSON           FLAT_TREE  [] json + manual                                            
cbor/jackson/databind              ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  []                                                          
avro-generic                       MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
capnproto                          CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
kryo-auto                          ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] no class registration, references                        
json/jackson-jr/databind           ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
avro-specific                      MANUAL_OPT      BIN_CROSSLANG  UNKNOWN    []                                                          
json/protostuff-runtime            ZERO_KNOWLEDGE  JSON           FLAT_TREE  [] json + reflection                                        
fst                                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] default: JDK serialization drop-in-replacement mode      
json/jackson/databind              ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
xml/aalto-manual                   MANUAL_OPT      XML            UNKNOWN    []                                                          
jboss-marshalling-river-ct         CLASSES_KNOWN   BINARY         FULL_GRAPH [] full graph with preregistered classes                    
xml/woodstox-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
json/gson/manual                   MANUAL_OPT      JSON           FLAT_TREE  []                                                          
jboss-marshalling-river-manual     MANUAL_OPT      BINARY         FULL_GRAPH [] full graph with manual optimizations                     
xml/jackson/databind               ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
hessian                            ZERO_KNOWLEDGE  BIN_CROSSLANG  FULL_GRAPH []                                                          
json/gson/databind                 ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/json-smart/manual-tree        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/gson/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
bson/mongodb/manual                MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
xml/fastinfo-manual                MANUAL_OPT      XML            UNKNOWN    []                                                          
xml/xstream+c-aalto                MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/javolution/manual              MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/xstream+c-fastinfo             MANUAL_OPT      XML            FLAT_TREE  []                                                          
xml/xstream+c-woodstox             MANUAL_OPT      XML            FLAT_TREE  []                                                          
jboss-serialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
json/svenson/databind              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json.simple/manual            MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/org.json/manual-tree          MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/javax-stream/glassfish        MANUAL_OPT      JSON           FLAT_TREE  []                                                          
xml/xstream+c                      ZERO_KNOWLEDGE  XML            FLAT_TREE  []                                                          
xml/JAXB/aalto                     CLASSES_KNOWN   XML            FULL_GRAPH []                                                          
json/javax-tree/glassfish          ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
jboss-marshalling-river            ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] full graph zero knowledge                                
xml/exi-manual                     ZERO_KNOWLEDGE  XML            UNKNOWN    []                                                          
json/flexjson/databind             ZERO_KNOWLEDGE  JSON           FULL_GRAPH []                                                          
java-built-in-serializer           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
json/jsonij/manual-jpath           MANUAL_OPT      JSON           FLAT_TREE  []                                                          
java-built-in                      ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
stephenerialization                ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] null                                                     
jboss-marshalling-serial           ZERO_KNOWLEDGE  BINARY         FULL_GRAPH []                                                          
json/protobuf                      CLASSES_KNOWN   JSON           FLAT_TREE  []                                                          
json/argo/manual-tree              MANUAL_OPT      JSON           FLAT_TREE  []                                                          
json/json-lib/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
xml/JAXB                           CLASSES_KNOWN   XML            FULL_GRAPH []                                                          
</pre>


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
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:989,855,1863|500,1220,1094&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2957&chxr=1,0,2957&chxt=y,x&chxl=0:|capnproto|msgpack%2Fdatabind|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:150,152,210|86,90,190&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,400&chxr=1,0,400&chxt=y,x&chxl=0:|capnproto|protobuf|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                              300     989     501    1489    242   152
msgpack/databind                       61     855    1220    2075    236   150
capnproto                              59    1863    1094    2957    400   210
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:989,855,1863|500,1220,1094&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2957&chxr=1,0,2957&chxt=y,x&chxl=0:|capnproto|msgpack%2Fdatabind|protobuf'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x74&chd=t:150,152,210|86,90,190&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,400&chxr=1,0,400&chxt=y,x&chxl=0:|capnproto|protobuf|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protobuf                              300     989     501    1489    242   152
msgpack/databind                       61     855    1220    2075    236   150
capnproto                              59    1863    1094    2957    400   210
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:928,1933|1294,1050&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2983&chxr=1,0,2983&chxt=y,x&chxl=0:|avro-generic|msgpack%2Fmanual'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:136,150|88,86&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,236&chxr=1,0,236&chxt=y,x&chxl=0:|msgpack%2Fmanual|avro-generic'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
msgpack/manual                         60     928    1295    2222    236   150
avro-generic                          344    1933    1050    2983    224   136
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:855,928|1220,1294&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2222&chxr=1,0,2222&chxt=y,x&chxl=0:|msgpack%2Fmanual|msgpack%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:150,150|86,86&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,236&chxr=1,0,236&chxt=y,x&chxl=0:|msgpack%2Fmanual|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
msgpack/databind                       61     855    1220    2075    236   150
msgpack/manual                         60     928    1295    2222    236   150
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
protobuf                              300     989     501    1489    242   152
msgpack/databind                       61     855    1220    2075    236   150
msgpack/manual                         60     928    1295    2222    236   150
capnproto                              59    1863    1094    2957    400   210
avro-generic                          344    1933    1050    2983    224   136
</pre>



<pre>                                   Effort          Format         Structure  Misc
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
msgpack/manual                     MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
capnproto                          CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
avro-generic                       MANUAL_OPT      BIN_CROSSLANG  FLAT_TREE  []                                                          
</pre>


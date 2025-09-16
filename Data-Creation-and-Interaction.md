## Creating New ETD Records

(Note that this can now be faked using admin/submissions ... but there are times we will want to work with the code as if it was receiving HTTP POST requests from PeopleSoft.)

New ETD records are created when the Registrar’s Office submits an XML message to the application using HTTP POST. You can do this on the command line using the following syntax.

`curl --user <username>:<password> -X POST -H 'Content-Type: application/xml' -d "<XML Payload>" URL`

Use the `DLSS_ADMIN` and `DLSS_ADMIN_PW` as the credentials here (get values from shared_configs).


For example:

`curl --user username:password -X POST -H 'Content-Type: application/xml' -d '<DISSERTATION> <dissertationid>1234567890</dissertationid> <title>My Dissertation</title> <type>Dissertation</type> <vpname>Patricia J. Gumport</vpname> <readerapproval>Not Submitted</readerapproval> <readercomment/> <readeractiondttm> </readeractiondttm> <regapproval>Not Submitted</regapproval> <regactiondttm> </regactiondttm> <regcomment/> <documentaccess>Yes</documentaccess> <schoolname>School of Medicine</schoolname> <degreeconfyr>2009</degreeconfyr>  <reader> <sunetid>dedwards</sunetid> <prefix/> <name>Edwards, Doris</name> <suffix/> <type>int</type> <univid>567</univid> <readerrole>Doct Dissert Co-Adv (AC)</readerrole> <finalreader>Yes</finalreader> </reader> <univid>123</univid> <sunetid>lforest</sunetid> <name>Forest, Lester</name> <career code="MED">Medicine</career> <program code="MED">Medical</program> <plan code="ANT">Neurology</plan> <degree>PHD</degree> <subplan code=""> </subplan> </DISSERTATION>' http://0.0.0.0:3000/etds`

For more information and sample XML, see

https://consul.stanford.edu/pages/viewpage.action?title=Creating+test+ETDs&spaceKey=ETD


## Updating Existing ETD Records

The Registrar's initial XML request creates a dissertation ID as shown in the `<dissertationid>` field above. Once the request to create the ETD has been successfully executed, the student may enter metadata and upload a PDF using the web browser interface at

`http(s)://<hostname>/submit/<identifier>`

For the example above, your localhost address would be

http://0.0.0.0:3000/submit/1234567890

## Registrar's Commands for Changing ETD State

The Registrar's office may send XML to our ETD application in order to alter the state of an existing ETD record. For example, they may ask for formatting changes. Below are actual log messages pertaining to such updates (they closely follow the XML example [here](https://consul.stanford.edu/download/attachments/123241672/etd-D1.xml?version=1&modificationDate=1264009921000&api=v2)).

*NOTE* the readeractiondttm and regactiondttm dates must occur after the recorded submit_date for the ETD or the action will be ignored.

### readerapproval Approved
Example:
```
curl --user username:password -X POST -H 'Content-Type: application/xml' -d '
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>1234567890</dissertationid>
  <title>From Opportunity to Strategy: How executives create a system of interdependent strategic decisions</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2018</degreeconfyr>
  <schoolname>School of Engineering</schoolname>
  <readerapproval>Approved</readerapproval>
  <readercomment> </readercomment>
  <readeractiondttm>04/16/2019 09:44:49</readeractiondttm>
  <regapproval>Approved</regapproval>
  <regcomment> </regcomment>
  <regactiondttm>04/16/2019 09:44:49</regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>01234567</univid>
    <sunetid>kme</sunetid>
    <prefix/>
    <name>Eisenhardt, Kathleen</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>01234577</univid>
    <sunetid>rkatila</sunetid>
    <prefix/>
    <name>Katila, Riitta</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>01233456</univid>
    <sunetid>cee</sunetid>
    <prefix/>
    <name>Eesley, Charles</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
</reader>   <univid>0111111</univid>
  <sunetid>tott</sunetid>
  <prefix/>
  <name>Ott, Timothy Edward</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="MGTSC">Mgmt Sci &amp; Engineering</program>
  <plan code="MGTSC-PHD">Management Science and Engineering</plan>
  <degree>PHD</degree>
  <term>1184</term>
  <sub deadline="2018-03-16"/>
  <subplan code=""/>
</DISSERTATION>' https://0.0.0.0:3000/etds
```


```
Processing EtdsController#create (for 172.27.36.165 at 2018-01-30 09:34:02) [POST]
  Parameters: {"sunetid"=>"tott", "readercomment"=>{}, "degree"=>"PHD", "career"=>{"content"=>"Graduate", "code"=>"GR"}, "reader"=>[{"sunetid"=>"kme", "suffix"=>{}, "univid"=>"000", "readerrole"=>"Doct Dissert Advisor (AC)", "name"=>"Eisenhardt, Kathleen", "type"=>"int", "finalreader"=>"Yes", "prefix"=>{}}, {"sunetid"=>"rkatila", "suffix"=>{}, "univid"=>"111", "readerrole"=>"Doct Dissert Reader (AC)", "name"=>"Katila, Riitta", "type"=>"int", "finalreader"=>"No", "prefix"=>{}}, {"sunetid"=>"cee", "suffix"=>{}, "univid"=>"222", "readerrole"=>"Doct Dissert Reader (AC)", "name"=>"Eesley, Charles", "type"=>"int", "finalreader"=>"No", "prefix"=>{}}], "plan"=>{"content"=>"Management Science and Engineering", "code"=>"MGTSC-PHD"}, "program"=>{"content"=>"Mgmt Sci & Engineering", "code"=>"MGTSC"}, "suffix"=>{}, "vpname"=>"Patricia J. Gumport", "sub"=>{"deadline"=>"2018-03-16"}, "documentaccess"=>"No", "regactiondttm"=>"01/30/2018 09:33:49", "degreeconfyr"=>"2018", "univid"=>"333", "regcomment"=>{}, "readerapproval"=>"Approved", "title"=>"From Opportunity to Strategy: How executives create a system of interdependent strategic decisions", "dissertationid"=>"1234567890", "term"=>"1184", "regapproval"=>"Approved", "readeractiondttm"=>"01/25/2018 18:45:35", "schoolname"=>"School of Engineering", "subplan"=>{"code"=>""}, "name"=>"Ott, Timothy Edward", "type"=>"Dissertation", "prefix"=>{}}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>1234567890</dissertationid>
  <title>From Opportunity to Strategy: How executives create a system of interdependent strategic decisions</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2018</degreeconfyr>
  <schoolname>School of Engineering</schoolname>
  <readerapproval>Approved</readerapproval>
  <readercomment> </readercomment>
  <readeractiondttm>01/25/2018 18:45:35</readeractiondttm>
  <regapproval>Approved</regapproval>
  <regcomment> </regcomment>
  <regactiondttm>01/30/2018 09:33:49</regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>222</univid>
    <sunetid>kme</sunetid>
    <prefix/>
    <name>Eisenhardt, Kathleen</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>333</univid>
    <sunetid>rkatila</sunetid>
    <prefix/>
    <name>Katila, Riitta</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>444</univid>
    <sunetid>cee</sunetid>
    <prefix/>
    <name>Eesley, Charles</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <univid>555</univid>
  <sunetid>tott</sunetid>
  <prefix/>
  <name>Ott, Timothy Edward</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="MGTSC">Mgmt Sci &amp; Engineering</program>
  <plan code="MGTSC-PHD">Management Science and Engineering</plan>
  <degree>PHD</degree>
  <term>1184</term>
  <sub deadline="2018-03-16"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 1734ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### readerapproval Not Approved

```
Processing EtdsController#create (for 172.27.36.167 at 2018-01-30 15:06:36) [POST]
  Parameters: {"documentaccess"=>"No", "subplan"=>{"code"=>""}, "regcomment"=>{}, "vpname"=>"Patricia J. Gumport", "sub"=>{"deadline"=>"2018-03-16"}, "suffix"=>{}, "readeractiondttm"=>{}, "type"=>"Dissertation", "name"=>"Bierria, Alisa Marie", "prefix"=>{}, "regactiondttm"=>{}, "plan"=>{"content"=>"Philosophy", "code"=>"PHILO-PHD"}, "sunetid"=>"abierria", "regapproval"=>"Not Approved", "dissertationid"=>"1234567890", "term"=>"1184", "univid"=>"555", "readercomment"=>{}, "degreeconfyr"=>"2018", "program"=>{"content"=>"Philosophy", "code"=>"PHILO"}, "degree"=>"PHD", "career"=>{"content"=>"Graduate", "code"=>"GR"}, "schoolname"=>"Humanities & Sciences", "title"=>"Missing in Action: Agency, Race, & Recognition", "reader"=>[{"suffix"=>{}, "type"=>"int", "name"=>"Bidadanure, Juliana", "prefix"=>{}, "sunetid"=>"jbidadan", "finalreader"=>"No", "readerrole"=>"Doct Dissert Reader (AC)", "univid"=>"444"}, {"suffix"=>{}, "type"=>"int", "name"=>"Longino, Helen", "prefix"=>{}, "sunetid"=>"hlongino", "finalreader"=>"Yes", "readerrole"=>"Doct Dissert Advisor (AC)", "univid"=>"333"}, {"suffix"=>{}, "type"=>"int", "name"=>"Moya, Paula", "prefix"=>{}, "sunetid"=>"pmoya", "finalreader"=>"No", "readerrole"=>"Doct Dissert Reader (AC)", "univid"=>"222"}, {"suffix"=>{}, "type"=>"ext", "name"=>"Chatterji,Angana", "prefix"=>"Dr", "sunetid"=>{}, "finalreader"=>"N", "readerrole"=>"Outside Reader", "univid"=>{}}], "readerapproval"=>"Not Approved"}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>1234567890</dissertationid>
  <title>Missing in Action: Agency, Race, &amp; Recognition</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2018</degreeconfyr>
  <schoolname>Humanities &amp; Sciences</schoolname>
  <readerapproval>Not Approved</readerapproval>
  <readercomment/>
  <readeractiondttm> </readeractiondttm>
  <regapproval>Not Approved</regapproval>
  <regcomment/>
  <regactiondttm> </regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>333</univid>
    <sunetid>jbidadan</sunetid>
    <prefix/>
    <name>Bidadanure, Juliana</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>444</univid>
    <sunetid>hlongino</sunetid>
    <prefix/>
    <name>Longino, Helen</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>555</univid>
    <sunetid>pmoya</sunetid>
    <prefix/>
    <name>Moya, Paula</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="ext">
    <univid> </univid>
    <sunetid> </sunetid>
    <prefix>Dr</prefix>
    <name>Chatterji,Angana</name>
    <suffix> </suffix>
    <readerrole>Outside Reader</readerrole>
    <finalreader>N</finalreader>
  </reader>
  <univid>111</univid>
  <sunetid>abierria</sunetid>
  <prefix/>
  <name>Bierria, Alisa Marie</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="PHILO">Philosophy</program>
  <plan code="PHILO-PHD">Philosophy</plan>
  <degree>PHD</degree>
  <term>1184</term>
  <sub deadline="2018-03-16"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 2258ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### readerapproval Rejected

```
Processing EtdsController#create (for 172.27.36.165 at 2012-11-26 20:43:21) [POST]
  Parameters: {"sub"=>{"deadline"=>"2012-12-07"}, "plan"=>{"code"=>"EE-PHD", "content"=>"Electrical Engineering"}, "name"=>"Galal, Sameh Rady Sayed", "sunetid"=>"sameh06", "regcomment"=>{}, "reader"=>[{"name"=>"Dally, William", "sunetid"=>"dally", "prefix"=>{}, "univid"=>"222", "readerrole"=>"Doct Dissert Co-Adv (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Olukotun, Oyekunle", "sunetid"=>"kunle", "prefix"=>{}, "univid"=>"111", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Horowitz, Mark", "sunetid"=>"horowitz", "prefix"=>{}, "univid"=>"333", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}], "subplan"=>{"code"=>""}, "prefix"=>{}, "schoolname"=>"School of Engineering", "title"=>"Energy Efficient Floating-Point Unit Design", "term"=>"1132", "degree"=>"PHD", "univid"=>"444", "regapproval"=>"Not Approved", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>"11/26/2012 20:43:17", "type"=>"Dissertation", "dissertationid"=>"0000002084", "program"=>{"code"=>"EE", "content"=>"Electrical Engineer"}, "career"=>{"code"=>"GR", "content"=>"Graduate"}, "suffix"=>{}, "readercomment"=>"You said there were errors in this version", "readerapproval"=>"Rejected", "documentaccess"=>"Yes", "degreeconfyr"=>"2013", "regactiondttm"=>{}}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000002084</dissertationid>
  <title>Energy Efficient Floating-Point Unit Design</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2013</degreeconfyr>
  <schoolname>School of Engineering</schoolname>
  <readerapproval>Rejected</readerapproval>
  <readercomment>You said there were errors in this version</readercomment>
  <readeractiondttm>11/26/2012 20:43:17</readeractiondttm>
  <regapproval>Not Approved</regapproval>
  <regcomment/>
  <regactiondttm> </regactiondttm>
  <documentaccess>Yes</documentaccess>
  <reader type="int">
    <univid>123</univid>
    <sunetid>dally</sunetid>
    <prefix/>
    <name>Dally, William</name>
    <suffix/>
    <readerrole>Doct Dissert Co-Adv (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>321</univid>
    <sunetid>kunle</sunetid>
    <prefix/>
    <name>Olukotun, Oyekunle</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>244</univid>
    <sunetid>horowitz</sunetid>
    <prefix/>
    <name>Horowitz, Mark</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <univid>422</univid>
  <sunetid>sameh06</sunetid>
  <prefix/>
  <name>Galal, Sameh Rady Sayed</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="EE">Electrical Engineer</program>
  <plan code="EE-PHD">Electrical Engineering</plan>
  <degree>PHD</degree>
  <term>1132</term>
  <sub deadline="2012-12-07"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 1477ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### readerapproval Not Submitted

```
Processing EtdsController#create (for 172.27.36.167 at 2014-12-05 11:55:41) [POST]
  Parameters: {"sub"=>{"deadline"=>"2014-12-05"}, "plan"=>{"code"=>"GSB-PHD", "content"=>"Business Administration"}, "name"=>"Aldunate, Felipe Eduardo", "sunetid"=>"aldunate", "regcomment"=>{}, "reader"=>[{"name"=>"Koudijs, Peter", "sunetid"=>"koudijs", "prefix"=>{}, "univid"=>"444", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Perez-Gonzalez, Francisco", "sunetid"=>"fperezg", "prefix"=>{}, "univid"=>"555", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Jenter, Dirk", "sunetid"=>"djenter", "prefix"=>{}, "univid"=>"333", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}], "subplan"=>{"code"=>"GPFIN", "content"=>"Finance"}, "prefix"=>"Mr.", "schoolname"=>"Graduate School of Business", "title"=>"Essays in Empirical Corporate Finance", "term"=>"1152", "degree"=>"PHD", "univid"=>"444", "regapproval"=>"Not Approved", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>"12/04/2014 19:34:06", "type"=>"Dissertation", "dissertationid"=>"0000003615", "program"=>{"code"=>"GSBPH", "content"=>"Business Administration"}, "career"=>{"code"=>"GSB", "content"=>"Graduate School of Business"}, "suffix"=>{}, "readercomment"=>{}, "readerapproval"=>"Not Submitted", "documentaccess"=>"Yes", "degreeconfyr"=>"2015", "regactiondttm"=>{}}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000003615</dissertationid>
  <title>Essays in Empirical Corporate Finance</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2015</degreeconfyr>
  <schoolname>Graduate School of Business</schoolname>
  <readerapproval>Not Submitted</readerapproval>
  <readercomment> </readercomment>
  <readeractiondttm>12/04/2014 19:34:06</readeractiondttm>
  <regapproval>Not Approved</regapproval>
  <regcomment/>
  <regactiondttm> </regactiondttm>
  <documentaccess>Yes</documentaccess>
  <reader type="int">
    <univid>333</univid>
    <sunetid>koudijs</sunetid>
    <prefix/>
    <name>Koudijs, Peter</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>444</univid>
    <sunetid>fperezg</sunetid>
    <prefix/>
    <name>Perez-Gonzalez, Francisco</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>555</univid>
    <sunetid>djenter</sunetid>
    <prefix/>
    <name>Jenter, Dirk</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <univid>666</univid>
  <sunetid>aldunate</sunetid>
  <prefix>Mr.</prefix>
  <name>Aldunate, Felipe Eduardo</name>
  <suffix/>
  <career code="GSB">Graduate School of Business</career>
  <program code="GSBPH">Business Administration</program>
  <plan code="GSB-PHD">Business Administration</plan>
  <degree>PHD</degree>
  <term>1152</term>
  <sub deadline="2014-12-05"/>
  <subplan code="GPFIN">Finance</subplan>
</DISSERTATION>
Completed in 1146ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### regapproval Not Submitted

There were no entries in the logs I looked at so far for this.


### regapproval Not Approved

```
Processing EtdsController#create (for 172.27.36.165 at 2012-10-22 01:34:13) [POST]
  Parameters: {"sub"=>{"deadline"=>"2012-12-07"}, "plan"=>{"code"=>"CSB-PHD", "content"=>"Chemical and Systems Biology"}, "name"=>"Puri, Aaron Webster", "sunetid"=>"awpuri", "regcomment"=>{}, "reader"=>[{"name"=>"Chen, James", "sunetid"=>"jamechen", "prefix"=>{}, "univid"=>"123", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Bogyo, Matthew", "sunetid"=>"mbogyo", "prefix"=>"Dr", "univid"=>"234", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}, {"name"=>"Mochly-Rosen, Daria", "sunetid"=>"mochly", "prefix"=>{}, "univid"=>"1111", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Monack, Denise", "sunetid"=>"dmonack", "prefix"=>{}, "univid"=>"11111", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}], "subplan"=>{"code"=>""}, "prefix"=>{}, "schoolname"=>"School of Medicine", "title"=>"Dissecting Mechanisms of Bacterial Pathogenesis Using Chemical Probes", "term"=>"1132", "degree"=>"PHD", "univid"=>"11111", "regapproval"=>"Not Approved", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>{}, "type"=>"Dissertation", "dissertationid"=>"0000002062", "program"=>{"code"=>"CSB", "content"=>"Chemical and Systems Biology"}, "career"=>{"code"=>"GR", "content"=>"Graduate"}, "suffix"=>{}, "readercomment"=>{}, "readerapproval"=>"Not Approved", "documentaccess"=>"No", "degreeconfyr"=>"2013", "regactiondttm"=>{}}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000002062</dissertationid>
  <title>Dissecting Mechanisms of Bacterial Pathogenesis Using Chemical Probes</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2013</degreeconfyr>
  <schoolname>School of Medicine</schoolname>
  <readerapproval>Not Approved</readerapproval>
  <readercomment/>
  <readeractiondttm> </readeractiondttm>
  <regapproval>Not Approved</regapproval>
  <regcomment/>
  <regactiondttm> </regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>2222</univid>
    <sunetid>jamechen</sunetid>
    <prefix/>
    <name>Chen, James</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>3333</univid>
    <sunetid>mbogyo</sunetid>
    <prefix>Dr</prefix>
    <name>Bogyo, Matthew</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>444</univid>
    <sunetid>mochly</sunetid>
    <prefix/>
    <name>Mochly-Rosen, Daria</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>555</univid>
    <sunetid>dmonack</sunetid>
    <prefix/>
    <name>Monack, Denise</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <univid>333</univid>
  <sunetid>awpuri</sunetid>
  <prefix/>
  <name>Puri, Aaron Webster</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="CSB">Chemical and Systems Biology</program>
  <plan code="CSB-PHD">Chemical and Systems Biology</plan>
  <degree>PHD</degree>
  <term>1132</term>
  <sub deadline="2012-12-07"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 11790ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### regapproval Approved

```
Processing EtdsController#create (for 172.27.36.165 at 2012-10-24 14:02:48) [POST]
  Parameters: {"sub"=>{"deadline"=>"2012-12-07"}, "plan"=>{"code"=>"CSB-PHD", "content"=>"Chemical and Systems Biology"}, "name"=>"Puri, Aaron Webster", "sunetid"=>"awpuri", "regcomment"=>{}, "reader"=>[{"name"=>"Chen, James", "sunetid"=>"jamechen", "prefix"=>{}, "univid"=>"333", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Bogyo, Matthew", "sunetid"=>"mbogyo", "prefix"=>"Dr", "univid"=>"111", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}, {"name"=>"Mochly-Rosen, Daria", "sunetid"=>"mochly", "prefix"=>{}, "univid"=>"444", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Monack, Denise", "sunetid"=>"dmonack", "prefix"=>{}, "univid"=>"555", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}], "subplan"=>{"code"=>""}, "prefix"=>{}, "schoolname"=>"School of Medicine", "title"=>"Dissecting Mechanisms of Bacterial Pathogenesis Using Chemical Probes", "term"=>"1132", "degree"=>"PHD", "univid"=>"666", "regapproval"=>"Approved", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>"10/22/2012 21:56:59", "type"=>"Dissertation", "dissertationid"=>"0000002062", "program"=>{"code"=>"CSB", "content"=>"Chemical and Systems Biology"}, "career"=>{"code"=>"GR", "content"=>"Graduate"}, "suffix"=>{}, "readercomment"=>{}, "readerapproval"=>"Approved", "documentaccess"=>"No", "degreeconfyr"=>"2013", "regactiondttm"=>"10/24/2012 14:02:40"}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000002062</dissertationid>
  <title>Dissecting Mechanisms of Bacterial Pathogenesis Using Chemical Probes</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2013</degreeconfyr>
  <schoolname>School of Medicine</schoolname>
  <readerapproval>Approved</readerapproval>
  <readercomment> </readercomment>
  <readeractiondttm>10/22/2012 21:56:59</readeractiondttm>
  <regapproval>Approved</regapproval>
  <regcomment> </regcomment>
  <regactiondttm>10/24/2012 14:02:40</regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>777</univid>
    <sunetid>jamechen</sunetid>
    <prefix/>
    <name>Chen, James</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>333</univid>
    <sunetid>mbogyo</sunetid>
    <prefix>Dr</prefix>
    <name>Bogyo, Matthew</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>777</univid>
    <sunetid>mochly</sunetid>
    <prefix/>
    <name>Mochly-Rosen, Daria</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>123</univid>
    <sunetid>dmonack</sunetid>
    <prefix/>
    <name>Monack, Denise</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <univid>455</univid>
  <sunetid>awpuri</sunetid>
  <prefix/>
  <name>Puri, Aaron Webster</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="CSB">Chemical and Systems Biology</program>
  <plan code="CSB-PHD">Chemical and Systems Biology</plan>
  <degree>PHD</degree>
  <term>1132</term>
  <sub deadline="2012-12-07"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 1282ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### regapproval Rejected

```
Processing EtdsController#create (for 172.27.36.167 at 2015-02-24 08:57:24) [POST]
  Parameters: {"sub"=>{"deadline"=>"2015-03-13"}, "plan"=>{"code"=>"MI-PHD", "content"=>"Microbiology and Immunology"}, "name"=>"Bird, Sara Whitney", "sunetid"=>"birdie", "regcomment"=>"Remove/delete pages ii and iii from your dissertation.\n\nAxess automatically inserts these two pages during the submission process, and as a result you have duplicates.\n\nNo other format changes needed.\n\nResubmit correct dissertation before the deadline", "reader"=>[{"name"=>"Covert, Markus", "sunetid"=>"mcovert", "prefix"=>{}, "univid"=>"222", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Sonnenburg, Justin", "sunetid"=>"justins2", "prefix"=>{}, "univid"=>"333", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Kirkegaard, Karla", "sunetid"=>"karlak", "prefix"=>{}, "univid"=>"444", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}, {"name"=>"Monack, Denise", "sunetid"=>"dmonack", "prefix"=>{}, "univid"=>"555", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}], "subplan"=>{"code"=>""}, "prefix"=>{}, "schoolname"=>"School of Medicine", "title"=>"Nonlytic spread of a naked virus", "term"=>"1154", "degree"=>"PHD", "univid"=>"666", "regapproval"=>"Rejected", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>"02/14/2015 14:59:26", "type"=>"Dissertation", "dissertationid"=>"0000003680", "program"=>{"code"=>"MI", "content"=>"Microbiology & Immunol"}, "career"=>{"code"=>"GR", "content"=>"Graduate"}, "suffix"=>{}, "readercomment"=>{}, "readerapproval"=>"Approved", "documentaccess"=>"No", "degreeconfyr"=>"2015", "regactiondttm"=>"02/24/2015 08:57:13"}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000003680</dissertationid>
  <title>Nonlytic spread of a naked virus</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2015</degreeconfyr>
  <schoolname>School of Medicine</schoolname>
  <readerapproval>Approved</readerapproval>
  <readercomment> </readercomment>
  <readeractiondttm>02/14/2015 14:59:26</readeractiondttm>
  <regapproval>Rejected</regapproval>
  <regcomment>Remove/delete pages ii and iii from your dissertation.

Axess automatically inserts these two pages during the submission process, and as a result you have duplicates.

No other format changes needed.

Resubmit correct dissertation before the deadline</regcomment>
  <regactiondttm>02/24/2015 08:57:13</regactiondttm>
  <documentaccess>No</documentaccess>
  <reader type="int">
    <univid>333</univid>
    <sunetid>mcovert</sunetid>
    <prefix/>
    <name>Covert, Markus</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>333</univid>
    <sunetid>justins2</sunetid>
    <prefix/>
    <name>Sonnenburg, Justin</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>555</univid>
    <sunetid>karlak</sunetid>
    <prefix/>
    <name>Kirkegaard, Karla</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>888</univid>
    <sunetid>dmonack</sunetid>
    <prefix/>
    <name>Monack, Denise</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <univid>999</univid>
  <sunetid>birdie</sunetid>
  <prefix/>
  <name>Bird, Sara Whitney</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="MI">Microbiology &amp; Immunol</program>
  <plan code="MI-PHD">Microbiology and Immunology</plan>
  <degree>PHD</degree>
  <term>1154</term>
  <sub deadline="2015-03-13"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 1178ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```


### regapproval Reject with Modification

```
Processing EtdsController#create (for 172.27.36.165 at 2012-11-22 23:52:33) [POST]
  Parameters: {"sub"=>{"deadline"=>"2012-12-07"}, "plan"=>{"code"=>"CHEM-PHD", "content"=>"Chemistry"}, "name"=>"Sengupta, Debanti", "sunetid"=>"debanti", "regcomment"=>"Please resubmit correct version before the deadline.  Please also include required dissertaton title page.", "reader"=>[{"name"=>"Heilshorn, Sarah", "sunetid"=>"sarah7", "prefix"=>{}, "univid"=>"999", "readerrole"=>"Doct Dissert Advisor (AC)", "type"=>"int", "finalreader"=>"Yes", "suffix"=>{}}, {"name"=>"Khosla, Chaitan", "sunetid"=>"khosla", "prefix"=>"Prof", "univid"=>"999", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}, {"name"=>"Huestis, Wray", "sunetid"=>"whh", "prefix"=>{}, "univid"=>"999", "readerrole"=>"Doct Dissert Reader (AC)", "type"=>"int", "finalreader"=>"No", "suffix"=>{}}], "subplan"=>{"code"=>""}, "prefix"=>{}, "schoolname"=>"Humanities & Sciences", "title"=>"Protein Engineered Biomaterials for Muscle Tissue Engineering Applications", "term"=>"1132", "degree"=>"PHD", "univid"=>"999", "regapproval"=>"Reject with Modification", "vpname"=>"Patricia J. Gumport", "readeractiondttm"=>{}, "type"=>"Dissertation", "dissertationid"=>"0000002086", "program"=>{"code"=>"CHEM", "content"=>"Chemistry"}, "career"=>{"code"=>"GR", "content"=>"Graduate"}, "suffix"=>{}, "readercomment"=>{}, "readerapproval"=>"Not Approved", "documentaccess"=>"Yes", "degreeconfyr"=>"2013", "regactiondttm"=>"11/22/2012 23:52:24"}
content-type HTTP header:
application/xml
RAW XML:
<?xml version="1.0"?>
<DISSERTATION>
  <dissertationid>0000002086</dissertationid>
  <title>Protein Engineered Biomaterials for Muscle Tissue Engineering Applications</title>
  <type>Dissertation</type>
  <vpname>Patricia J. Gumport</vpname>
  <degreeconfyr>2013</degreeconfyr>
  <schoolname>Humanities &amp; Sciences</schoolname>
  <readerapproval>Not Approved</readerapproval>
  <readercomment/>
  <readeractiondttm> </readeractiondttm>
  <regapproval>Reject with Modification</regapproval>
  <regcomment>Please resubmit correct version before the deadline.  Please also include required dissertaton title page.</regcomment>
  <regactiondttm>11/22/2012 23:52:24</regactiondttm>
  <documentaccess>Yes</documentaccess>
  <reader type="int">
    <univid>333</univid>
    <sunetid>sarah7</sunetid>
    <prefix/>
    <name>Heilshorn, Sarah</name>
    <suffix/>
    <readerrole>Doct Dissert Advisor (AC)</readerrole>
    <finalreader>Yes</finalreader>
  </reader>
  <reader type="int">
    <univid>333</univid>
    <sunetid>khosla</sunetid>
    <prefix>Prof</prefix>
    <name>Khosla, Chaitan</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <reader type="int">
    <univid>333</univid>
    <sunetid>whh</sunetid>
    <prefix/>
    <name>Huestis, Wray</name>
    <suffix/>
    <readerrole>Doct Dissert Reader (AC)</readerrole>
    <finalreader>No</finalreader>
  </reader>
  <univid>333</univid>
  <sunetid>debanti</sunetid>
  <prefix/>
  <name>Sengupta, Debanti</name>
  <suffix/>
  <career code="GR">Graduate</career>
  <program code="CHEM">Chemistry</program>
  <plan code="CHEM-PHD">Chemistry</plan>
  <degree>PHD</degree>
  <term>1132</term>
  <sub deadline="2012-12-07"/>
  <subplan code=""/>
</DISSERTATION>
Completed in 1528ms (View: 1, DB: 0) | 200 OK [https://etd.stanford.edu/etds]
```

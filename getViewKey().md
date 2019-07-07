<p><b>getViewKey()</b> method returns your view key.
</p>

<p>No input.
</p>

<p>Output: 
</p>
<table cellspacing="0" cellpadding="5" border="1">
<tr>
<th>
Argument
</th>
<th>
Description
</th>
<th>
Format
</th>
<th>
Example
</th>
</tr>
<tr>
<td>
viewSecretKey
</td>
<td>
Private view key
</td>
<td>
string
</td>
<td>
4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907
</td>
</tr>
</table>


<p>Input Example:
</p>

<pre> {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getViewKey'
 }
</pre>



<p>Return value example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'viewSecretKey':'4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907'
   }
 }
</pre>

        </div>

    </div>
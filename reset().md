<p><b>reset()</b> method allows you to re-sync your wallet.
</p>

<p>Input. 
</p>
<table cellspacing="0" cellpadding="5" border="1">
<tr>
<th>
Argument
</th>
<th>
Mandatory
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
<td align="center">
No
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


<p>No output in case of success.
</p>

<p><b>Important:</b> If the view_secret_key was not pointed out reset() methods resets the wallet and re-syncs it. If the view_secret_key argument was pointed out reset() method substitutes the existing wallet with a new one with a specified view_secret_key and creates an address for it. 
</p>

<p>Input value example:
</p>

<pre> {  
   'params':{  
      'viewSecretKey':'4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'reset'
 }
</pre>


<p>Output value example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
   }
 }
</pre>

        </div>

    </div>
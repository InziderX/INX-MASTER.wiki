<p><b>getSpendKeys()</b> method returns your spend keys.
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
address
</td>
<td>
Yes
</td>
<td>
Valid and existing in this container address
</td>
<td>
string
</td>
<td>
22p4wUHAMndSscvtYErtqUaYrcUTvrZ9zhWwxc3JtkBHAnw4FJqenZyaePSApKWwJ5BjCJz1fKJoA6QHn5j6bVHg8A8dyhp
</td>
</tr>
</table>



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
spendSecretKey
</td>
<td>
Private spend key
</td>
<td>
string
</td>
<td>
4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907
</td>
</tr>
<tr>
<td>
spendPublicKey
</td>
<td>
Public spend key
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
      'address':'22p4wUHAMndSscvtYErtqUaYrcUTvrZ9zhWwxc3JtkBHAnw4FJqenZyaePSApKWwJ5BjCJz1fKJoA6QHn5j6bVHg8A8dyhp'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getSpendKeys'
 }
</pre>



<p>Return value example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'spendSecretKey':'4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907'
      'spendPublicKey':'4a2583e42d010e8aabfed22743789569714196246bf01b5f2fec35af9232d907'
   }
 }
</pre>

        </div>

    </div>
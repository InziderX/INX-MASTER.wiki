<p><b>getAddresses()</b> method returns an array of your RPC Wallet's addresses.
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
<td align="center">
addresses
</td>
<td>
Array of strings, where each strings is an address
</td>
<td align="center">
array
</td>
<td align="center">
See below
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getAddresses'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'addresses':[  
         '2785gGLpyMJhw4JFVVd4vMDeRMmvTNda9MMgQNBd8se2a1mNRcKYubnaCk5zubLSefZAAmjDk9Fyejb2hVDRZQ23MB2BgUW',
         '2785gGLpyMJhw4JFVVd5kFDeRMmvTNda9CClNASd8se2a1mNRcKYubnaCk5zubLSefZAAmjDk9Fyejb2hVDRZQ23MB2BgUW'
      ]
   }
 }
</pre>

        </div>

    </div>
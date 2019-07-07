<p><b>getBalance()</b> method returns a balance for a specified address.
</p>
<p><b>Please note:</b> If address is not specified, returns a cumulative balance of all RPC Wallet's addresses.
</p>

<p>Input: 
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
<td align="center">
address
</td>
<td align="center">
No
</td>
<td>
Valid and existing address in this particular wallet
</td>
<td align="center">
string
</td>
<td align="center">
2785gGLpyMJhw4JFVVd4vMDeRMmvTNda9MMgQNBd8se2a1mNRcKYubnaCk5zubLSefZAAmjDk9Fyejb2hVDRZQ23MB2BgUW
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
<td align="center">
availableBalance
</td>
<td>
Available balance of the specified address
</td>
<td align="center">
uint64
</td>
<td align="center">
123123
</td>
</tr>
<tr>
<td align="center">
lockedAmount
</td>
<td>
Locked amount of the specified address
</td>
<td align="center">
uint64
</td>
<td align="center">
123123
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {  
   'params':{  
      'address':'2785gGLpyMJhw4JFVVd4vMDeRMmvTNda9MMgQNBd8se2a1mNRcKYubnaCk5zubLSefZAAmjDk9Fyejb2hVDRZQ23MB2BgUW'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getBalance'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'lockedAmount':210,
      'availableBalance':110
   }
 }
</pre>

        </div>

    </div>

<p><b>createAddress()</b> method creates an additional address in your wallet. 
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
secretSpendKey
</td>
<td align="center">
No
</td>
<td>
Private spend key. If secretSpendKey was specified, RPC Wallet creates spend address
</td>
<td align="center">
string
</td>
<td align="center">

</td>
</tr>
<tr>
<td align="center">
publicSpendKey
</td>
<td align="center">
No
</td>
<td>
Public spend key. If publicSpendKey was specified, RPC Wallet creates view address
</td>
<td align="center">
string
</td>
<td align="center">

</td>
</tr>
</table>

<p><b>Note:</b> If none of the above mentioned parameters were specified, RPC Wallet creates spend address with generated spend key. 
</p>
<p><b>Note:</b> both above mentioned parameters can't be present in a single request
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
address
</td>
<td>
Created address
</td>
<td>
string
</td>
<td>
2A8CkYbbEqSSeGPZPmfVvyUMR3PB1RxQ4XTGE2x7cFsUhxe4hwPzJJBd4TQ38Mc3R7hqRXuU13ABxUqLbtcoyvETNt7MqSw
</td>
</tr>
</table>


<p>Input value example:
</p>

<pre> {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'createAddress'
 }
</pre>


<p>Output value example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'address':'21H8EaE5gVG93iFdcuYPcuefGiLpZrJGbbi19Dg41GWJDoghsv2JpCj7oUzixyP5edBPTKwAWHEpEiLpnGgxPjVxHHeovpL'
   }
 }
</pre>

        </div>

    </div>
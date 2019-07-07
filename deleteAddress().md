<p><b>deleteAddress()</b> method deletes a specified address. 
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
Yes
</td>
<td>
An address to be deleted.
</td>
<td align="center">
string
</td>
<td>
2A8CkYbbEqSSeGPZPmfVvyUMR3PB1RxQ4XTGE2x7cFsUhxe4hwPzJJBd4TQ38Mc3R7hqRXuU13ABxUqLbtcoyvETNt7MqSw
</td>
</tr>
</table>


<p>Output: 
</p>
<p>In case of success returns an empty JSON object.
</p>

<p>Input example:
</p>

<pre> {  
   'params':{  
      'address':'239eXvWMH2d5X8cpDt2ExK51chEG7Ag6JZtvnSRQzBaRbP9Ug3ewFiT7oUzixyP5edBPTKwAWHEpEiLpnGgxPjVxHJ6ZYC5'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'deleteAddress'
 }
</pre>


<p>Output example:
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
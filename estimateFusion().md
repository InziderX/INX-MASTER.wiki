<p><b>estimateFusion()</b> method counts the number of unspent outputs of the specified addresses and returns how many of those outputs can be optimized.
</p>
<p>This method is used to understand if a fusion transaction can be created. If <b>fusionReadyCount</b> returns a value = 0, then a fusion transaction cannot be created.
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
threshold
</td>
<td align="center">
Yes
</td>
<td>
Value that determines which outputs will be optimized. Only the outputs, lesser than the threshold value, will be included into a fusion transaction.
</td>
<td align="center">
uint64
</td>
<td align="center">
1000000
</td>
</tr>
<tr>
<td align="center">
addresses
</td>
<td align="center">
No
</td>
<td>
Array of strings, where each string is an address to take the funds from.
</td>
<td align="center">
array
</td>
<td align="center">
See below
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
totalOutputCount
</td>
<td>
Total number of unspent outputs of the specified addresses.
</td>
<td align="center">
uint64
</td>
<td align="center">
1000
</td>
</tr>
<tr>
<td align="center">
fusionReadyCount
</td>
<td>
Number of outputs that can be optimized.
</td>
<td align="center">
uint64
</td>
<td align="center">
50
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {  
   'params':{  
      'threshold':1000000,
      'addresses':[  
         '27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh',
         '24JtjYsLdSJKNNDCPGdMco5NbMBLqVWZ5ZiW5vzjXQUrLpMs1MRnfTQ3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFXHARwn',
         '21fYPCpaM3ochSSyLnhDAhgw1yV5WPb5c1BfyX5eidbMGyEPgnbSgJW3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX8VQMv'
      ]
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'estimateFusion'
 }
</pre>



<p>Output example:
</p>

<pre> {
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'totalOutputCount':1000,
      'fusionReadyCount':50
   }
 }
</pre>

        </div>

    </div>
<p><b>sendFusionTransaction()</b> method allows you to send a fusion transaction, by taking funds from selected addresses and transferring them to the destination address. 
</p>
<p>If there aren't any outputs that can be optimized, <b>sendFusionTransaction()</b> will return an error. You can use <b>estimateFusion</b> to check the outputs, available for the optimization.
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
anonymity
</td>
<td align="center">
Yes
</td>
<td>
Privacy level (a discrete number from 1 to infinity). Level 6 and higher is recommended.
</td>
<td align="center">
uint64
</td>
<td align="center">
6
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
<tr>
<td align="center">
destinationAddress
</td>
<td align="center">
No
</td>
<td>
An address that the optimized funds will be sent to. Valid and existing in this container address.
</td>
<td align="center">
string
</td>
<td align="center">
27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh
</td>
</tr>
</table>

<p>Note: if container contains only 1 address, <b>destinationAddress</b> field can be left empty and the funds are going to be sent to this address.
</p>
<p>Note: if <b>addresses</b> field contains only 1 address, <b>destinationAddress</b> can be left empty and the funds are going to be sent to this address.
</p>
<p>Note: in the rest of the cases, <b>destinationAddress</b> field is mandatory and must contain an address.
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
transactionHash
</td>
<td>
Hash of the sent transaction.
</td>
<td>
string
</td>
<td>
93faedc8b8a80a084a02dfeffd163934746c2163f23a1b6022b32423ec9ae08f
</td>
</tr>
</table>


<p>Input Example:
</p>

<pre> {  
   'params':{  
      'anonymity':6,
      'threshold':1000000,
      'addresses':[  
         '27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh',
         '24JtjYsLdSJKNNDCPGdMco5NbMBLqVWZ5ZiW5vzjXQUrLpMs1MRnfTQ3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFXHARwn',
         '21fYPCpaM3ochSSyLnhDAhgw1yV5WPb5c1BfyX5eidbMGyEPgnbSgJW3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX8VQMv'
      ],
      'destinationAddress':'27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'sendFusionTransaction'
 }
</pre>



<p>Return value example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transactionHash':'93faedc8b8a80a084a02dfeffd163934746c2163f23a1b6022b32423ec9ae08f'
   }
 }
</pre>

        </div>

    </div>
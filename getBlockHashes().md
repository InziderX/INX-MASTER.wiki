<p><b>getBlockHashes()</b> method returns an array of block hashes for a specified block range.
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
firstBlockIndex
</td>
<td align="center">
Yes
</td>
<td>
Starting height
</td>
<td align="center">
uint32
</td>
<td align="center">
123123
</td>
</tr>
<tr>
<td align="center">
blockCount
</td>
<td align="center">
Yes
</td>
<td>
Number of blocks to process
</td>
<td align="center">
uint32
</td>
<td align="center">
20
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
blockHashes
</td>
<td>
Array of strings, where each element is a block hash
</td>
<td align="center">
array
</td>
<td align="center">
example
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {  
   'params':{  
      'blockCount':11,
      'firstBlockIndex':0
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getBlockHashes'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'blockHashes':[  
         '8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4',
         '657cd1c33df7f4250d581c97db665cb4a1856ebfadd6efabaeab745c2c76b1be',
         '21047174f74576b6722e72646d7bd553e17d7c9f07fef05151bb1f9df7ed9dd8',
         '504b9bfb2cd34531551cb2d68ea3e34e030d991164589ba7ed24e16fed3ea374',
         'd9d36b5226d11b2cf60e3cf2038b21032c4ac753eabc32fbdd506158f95a69ca',
         '171be105f8e39729838144c78ced336d0ebc29a4bd2c7a22901c0e8c0eaabb42',
         '5f7933bd0257649a44e571d59a9f4083297acbdd338c1c0094a7226ade8d0f0f',
         '967fd52a57e8193f56329bb37abdddce717098429f62c00776342c605a28e19b',
         '6b1a21634a3d72821c43a244af16098eba7c0a59a2e409efa38bd420702f7594',
         '7bb5ca944c5f916f80d50246f48789cc4605efd166efc2308553fe0d208fbe12',
         '83dfef7c288121d87e60f52c74d3da6b422d4b8581ce732ef8b54273bd6c4f45'
      ]
   }
 }
</pre>

        </div>

    </div>
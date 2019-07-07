<p><b>getTransactionHashes()</b> method returns an array of block and transaction hashes.
</p>
<p>Transaction consists of transfers. Transfer is an amount-address pair. There could be several transfers in a single transaction.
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
addresses
</td>
<td align="center">
No
</td>
<td>
Array of strings, where each string is an address
</td>
<td align="center">
array
</td>
<td align="center">
2AFUzhkRatH2kQ19RaUNiE33mMQ3ejvJrGDhdDo77zn3RJQquQG7QBidoe7AD4EgBbChteaVesg3xcLVdq9EoCHH4NV9mxp
</td>
</tr>
<tr>
<td align="center">
blockHash
</td>
<td align="center">
<b>Only one of these parameters (blockHash or firstBlockIndex) is allowed.</b>
</td>
<td>
Hash of the starting block
</td>
<td align="center">
string
</td>
<td align="center">
f8f07ace392474bfbdc0fc30749a45f779a8aea10c489a103270f63ed88178ad
</td>
</tr>
<tr>
<td align="center">
firstBlockIndex
</td>
<td align="center">
<b>Only one of these parameters (blockHash or firstBlockIndex) is allowed.</b>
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
Number of blocks to return transaction hashes from
</td>
<td align="center">
uint32
</td>
<td align="center">
20
</td>
</tr>
<tr>
<td align="center">
paymentId
</td>
<td align="center">
No
</td>
<td>
Valid payment_id
</td>
<td align="center">
string
</td>
<td align="center">
somePaymentId
</td>
</tr>
</table>

<p><b>Note:</b> if <b>paymentId</b> parameter is set, getTransactionHashes() method returns transaction hashes of transactions that contain specified payment_id. (in the set block range)
</p>
<p><b>Note:</b> if <b>addresses</b> parameter is set, getTransactionHashes() method returns transaction hashes of transactions that contain transfer from at least one of specified addresses.
</p>
<p><b>Note:</b> if both above mentioned parameters are set, getTransactionHashes() method returns transaction hashes of transactions that contain both specified payment_id and transfer from at least one of specified addresses.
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
items
</td>
<td>
Array that contains: 
<ul>
<li>blockHash - string - hash of the block which contains transaction hashes</li>
<li>transactionHashes - array - array of strings, where each string is a transaction hash</li>
</ul>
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
      'blockCount':100,
      'firstBlockIndex':0,
      'addresses':[  
         '2AFUzhkRatH2kQ19RaUNiE33mMQ3ejvJrGDhdDo77zn3RJQquQG7QBidoe7AD4EgBbChteaVesg3xcLVdq9EoCHH4NV9mxp'
      ]
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getTransactionHashes'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'items':[  
         {  
            'transactionHashes':[  
                957dcbf54f327846ea0c7a16b2ae8c24ba3fa8305cc3bbc6424e85e7d358b44b
                25bb751814dd39bf46c972bd760e7516e34200f5e5dd02fda696671e11201f78
            ],
            'blockHash':'8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4'
         }
      ]
   }
</pre>

<p>}</p>
        </div>

    </div>
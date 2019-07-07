<p><b>createDelayedTransaction()</b> method creates a delayed transaction. Such transactions are not sent into the network automatically and should be pushed using <a class="internal absent" href="/rawcoin-project/rawcoin/wiki/Send_delayed_transaction_-_Bytecoin_RPC_Wallet_API">sendDelayedTransaction</a> method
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
See below
</td>
</tr>
<tr>
<td align="center">
transfers
</td>
<td align="center">
Yes
</td>
<td>
Array that contains: 
<ul>
<li>address - string</li>
<li>amount - int64</li>
</ul>
</td>
<td align="center">
array
</td>
<td>
"amount": 10000000000, 
"address": "28aYVwSsGMxCWJGCNe26GYPWVR2xLdGnSaHiv5WF8
MSa4CGuWfnj8eY2CrSUqPRjaqbYVApwxPjwtbPpA3XKjCZSUamsrZv"
</td>
</tr>
<tr>
<td align="center">
fee
</td>
<td align="center">
Yes
</td>
<td>
Transaction fee. Minimal fee in Bytecoin network is .01 BCN. This parameter should be specified in minimal available BCN units. For example, if your fee is .01 BCN, you should pass it as 1000000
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
unlockTime
</td>
<td align="center">
No
</td>
<td>
Height of the block until which transaction is going to be locked for spending.
</td>
<td align="center">
uint64
</td>
<td align="center">
0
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
extra
</td>
<td align="center">
No
</td>
<td>
String of variable length. Can contain A-Z, 0-9 characters.
</td>
<td align="center">
string
</td>
<td align="center">
something123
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
payment_id
</td>
<td align="center">
string
</td>
<td align="center">
somePaymentId
</td>
</tr>
<tr>
<td align="center">
changeAddress
</td>
<td align="center">
No
</td>
<td align="center">
Valid and existing in this container address.
</td>
<td align="center">
string
</td>
<td align="center">
27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh
</td>
</tr>
</table>


<p><b>Note</b>: if container contains only 1 address, <b>changeAddress</b> field can be left empty and the change is going to be sent to this address
</p>
<p><b>Note</b>: if <b>addresses</b> field contains only 1 address, <b>changeAddress</b> can be left empty and the change is going to be sent to this address
</p>
<p><b>Note</b>: in the rest of the cases, <b>changeAddress</b> field is mandatory and must contain an address. 
</p>
<p><b>Note:</b> outputs that were used for this transactions will be locked until the transaction is sent or cancelled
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
      'anonymity':0,
      'fee':1000000,
      'unlockTime':0,
      'paymentId':'somePaymentId',
      'addresses':[  
         '27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh',
         '24JtjYsLdSJKNNDCPGdMco5NbMBLqVWZ5ZiW5vzjXQUrLpMs1MRnfTQ3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFXHARwn',
         '21fYPCpaM3ochSSyLnhDAhgw1yV5WPb5c1BfyX5eidbMGyEPgnbSgJW3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX8VQMv'
      ],
      'transfers':[  
         {  
            'amount':123456,
            'address':'27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh'
         },
         {  
            'amount':234567,
            'address':'278g3wNw5W48DeGbjwxkW3XauBip64uYKS9eFveUHBfdRAG3dYHPZvqXy5BWbfuKEtWZ86PJZdRacAgr1x3gtP5nLyGcVt8'
         },
         {  
            'amount':345678,
            'address':'2AtjUXGmhP6CmbRxCtBESR4MjSGiWCQUTPCdsDpw72Co2pwzZT7rjnaBNRCSFCEygjNo5oe8mHyXU4Eip8szu4ZnAFyPW1a'
         }
      ],
      'changeAddress':'27eJo2S9eVo5N2G9zyjkqNBZPR6d2qvVD122vQMGAhcrjZjLu8nsMqk3c4KQ9iMJ4AV4fpBMccmjfJ4cu7uprKLNFX4qWNh'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'createDelayedTransaction'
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
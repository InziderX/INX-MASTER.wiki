<p><b>getTransaction()</b> method returns information about a particular transaction. 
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
transactionHash
</td>
<td align="center">
Yes
</td>
<td>
Hash of the requested transaction
</td>
<td align="center">
string
</td>
<td align="center">
example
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
transaction
</td>
<td>
Contains: 
<ul>
<li>transactionHash - string - hash of the transaction</li>
<li>blockIndex - uint32 - number of the block that contains a transaction (optional)</li>
<li>timestamp - uint64 - timestamp of the transaction (optional)</li>
<li>isBase - boolean - shows if the transaction is a coinbase transaction or not</li>
<li>unlockTime - uint64 - height of the block when transaction is going to be available for spending </li>
<li>amount - int64 - amount of the transaction</li>
<li>fee - uint64- transaction fee</li>
<li>extra - string - ?</li>
<li>paymentId - string - payment_id of the transaction (optional)</li>
<li>transfers - array - contains<ul>
<li>address - string </li>
<li>amount - int64</li>
</ul>
</li>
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
      'transactionHash':'92423b0857d36bd172b3f2effbd47ea477bfe0618a50c29d475542c6d5d1b835'
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getTransaction'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transaction':{  
         'fee':1000000,
         'extra':'0130b4472974f2deb9fae7d8fd6602b26396379f3fa05cca2430e10e9e60179f42',
         'timestamp':0,
         'blockIndex':4294967295,
         'state':0,
         'transactionHash':'92423b0857d36bd172b3f2effbd47ea477bfe0618a50c29d475542c6d5d1b835',
         'amount':-1703701,
         'unlockTime':0,
         'transfers':[  
            {  
               'amount':123456,
               'type':0,
               'address':'25AqTidmdu1awhLZPEUkumZEnM8Rt1fNsbpdRwEGNeLpDDfc1WW9RP6QsdENfxafTz4qE8vThbv413nXhs6WAzYeKBtgA98'
            },
            {  
               'amount':234567,
               'type':0,
               'address':'278g3wNw5W48DeGbjwxkW3XauBip64uYKS9eFveUHBfdRAG3dYHPZvqXy5BWbfuKEtWZ86PJZdRacAgr1x3gtP5nLyGcVt8'
            },
            {  
               'amount':345678,
               'type':0,
               'address':'2AtjUXGmhP6CmbRxCtBESR4MjSGiWCQUTPCdsDpw72Co2pwzZT7rjnaBNRCSFCEygjNo5oe8mHyXU4Eip8szu4ZnAFyPW1a'
            }
         ],
         'paymentId':'',
         'isBase':False
      }
   }
 }
</pre>

        </div>

    </div>
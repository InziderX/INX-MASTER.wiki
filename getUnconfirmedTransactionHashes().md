<p><b>getUnconfirmedTransactionHashes()</b> method returns information about the current unconfirmed transaction pool or for a specified addresses.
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
Array of strings, where each string is a valid address
</td>
<td align="center">
array
</td>
<td align="center">
See below
</td>
</tr>
</table>


<p><b>Note:</b> if <b>addresses</b> parameter is set, getUnconfirmedTransactionHashes() method returns transactions that contain transfer from at least one of specified addresses.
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
transactionHashes
</td>
<td>
Array of strings, where each string is a hash of an unconfirmed transaction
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
      'addresses':[  
         '26hM1rZa9wWFHSUBbdrof3C5BZ37s1XiLcVnK3xMSrn1583SEBQ98MnTHvsVSkNFbFWgjhrhmdNzgJDy3JudNV9BFMs66ao',
         '27am7ubgS834uVkpMgnqyKicxEJTLNJeL3QtC2zaJuHMbPyBkHcRBnQTHvsVSkNFbFWgjhrhmdNzgJDy3JudNV9BFLppiKL',
         '21pbz9qMWKq6xvFAYe723V4adjEF4ZXNrcJHZ1JFB2geHVwDFuze8A4THvsVSkNFbFWgjhrhmdNzgJDy3JudNV9BFLL4WH8'
      ]
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getUnconfirmedTransactionHashes'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'transactionHashes':[  
         ...,
         ...,
         ...
      ]
   }
 }
</pre>

        </div>

    </div>
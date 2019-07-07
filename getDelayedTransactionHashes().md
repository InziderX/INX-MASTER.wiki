<p><b>getDelayedTransactionHashes()</b> method returns hashes of delayed transactions.
</p>

<p>No input.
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
transactionHashes
</td>
<td>
Array of strings, where each string is a transaction hash
</td>
<td>
array
</td>
<td>
See below
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {
 	"jsonrpc": "2.0", 
 	"id": "1", 
 	"method": "getDelayedTransactionHashes"
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
            'transactionHashes':[  
                957dcbf54f327846ea0c7a16b2ae8c24ba3fa8305cc3bbc6424e85e7d358b44b
                25bb751814dd39bf46c972bd760e7516e34200f5e5dd02fda696671e11201f78
            ],
         }
      ]
   }
 }
</pre>

        </div>

    </div>
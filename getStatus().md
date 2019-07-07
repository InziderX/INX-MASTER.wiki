<p><b>getStatus()</b> method returns information about the current RPC Wallet state: block_count, known_block_count, last_block_hash and peer_count.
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
blockCount
</td>
<td>
Node's known number of blocks
</td>
<td align="center">
uint32
</td>
<td align="center">
123456
</td>
</tr>
<tr>
<td>
knownBlockCount
</td>
<td>
Maximum known number of blocks of all seeds that are connected to the node
</td>
<td align="center">
uint32
</td>
<td align="center">
123123
</td>
</tr>
<tr>
<td>
lastBlockHash
</td>
<td>
Hash of the last known block
</td>
<td align="center">
string
</td>
<td align="center">
8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4
</td>
</tr>
<tr>
<td>
peerCount
</td>
<td>
Connected peers number
</td>
<td align="center">
uint32
</td>
<td align="center">
5
</td>
</tr>
</table>


<p>Input example:
</p>

<pre> {  
   'params':{  
   },
   'jsonrpc':'2.0',
   'id':'test',
   'method':'getStatus'
 }
</pre>


<p>Output example:
</p>

<pre> {  
   'jsonrpc':'2.0',
   'id':'test',
   'result':{  
      'peerCount':2,
      'blockCount':1,
      'lastBlockHash':'8a6f1cb7ed7a9db4751d7b283a0482baff20567173dbfae136c9bceb188e51c4',
      'knownBlockCount':0
   }
 }
</pre>

        </div>

    </div>
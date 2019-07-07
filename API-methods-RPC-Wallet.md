<div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-mediawiki-content instapaper_body">
        <div class="markdown-body">
          
<p>To make a JSON PRC request to your Rawcoin RPC Wallet you should use POST request that looks like this:
</p>

<p>http://&lt;service address&gt;:&lt;service port&gt;/json_rpc
</p>
<p>Where:




</p><ul>
<li>&lt;service&gt;&lt;/service&gt; is an IP of Rawcoin RPC Wallet, if RPC Wallet is located on local machine it is either 127.0.0.1 or localhost,</li>
<li>&lt;service&gt;&lt;/service&gt; is Rawcoin RPC Wallet port, by default it is binded to 8070 port, but it can be manually binded to any port you want, read more about this here.</li>
</ul>
<h3>
<a id="user-content-rawcoin-rpc-wallet-api-methods" class="anchor" href="#rawcoin-rpc-wallet-api-methods" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a name="user-content-rawcoin_rpc_wallet_api_methods"></a><span>Rawcoin RPC Wallet API methods</span>
</h3>



<table cellspacing="0" cellpadding="5" border="1">
<tr>
<th>
Method
</th>
<th>
Description
</th>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Reset">reset</a>
</td>
<td>
reset() method allows you to re-sync your wallet.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Save">save</a>
</td>
<td>
save() method allows you to save your wallet by request.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-View-Key">getViewKey</a>
</td>
<td>
getViewKey() method returns address view key.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Spend-Keys">getSpendKeys</a>
</td>
<td>
getSpendKeys() method returns address spend keys.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Status">getStatus</a>
</td>
<td>
getStatus() method returns information about the current RPC Wallet state: block_count, known_block_count, last_block_hash and peer_count.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Addresses">getAddresses</a>
</td>
<td>
getAddresses() method returns an array of your RPC Wallet's addresses.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Create-Address">createAddress</a>
</td>
<td>
createAddress() method creates an address.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Delete-Address">deleteAddress</a>
</td>
<td>
deleteAddress() method deletes a specified address.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Balance">getBalance</a>
</td>
<td>
getBalance() method returns a balance for a specified address. If address is not specified, returns a cumulative balance of all RPC Wallet's addresses.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Block-Hashes">getBlockHashes</a>
</td>
<td>
getBlockHashes() method returns an array of block hashes for a specified block range.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Transaction-Hashes">getTransactionHashes</a>
</td>
<td>
getTransactionHashes() method returns an array of block and transaction hashes.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Transactions">getTransactions</a>
</td>
<td>
getTransactions() method returns information about the transactions in specified block range or for specified addresses.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Unconfirmed-Transaction-Hashes">getUnconfirmedTransactionHashes</a>
</td>
<td>
getUnconfirmedTransactionHashes() method returns information about the current unconfirmed transaction pool or for a specified addresses.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Transaction">getTransaction</a>
</td>
<td>
getTransaction() method returns information about the specified transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Send-Transaction">sendTransaction</a>
</td>
<td>
sendTransaction() method creates and sends a transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Create-Delayed-Transaction">createDelayedTransaction</a>
</td>
<td>
createDelayedTransaction() method creates but not sends a transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Get-Delayed-Transaction-Hashes">getDelayedTransactionHashes</a>
</td>
<td>
getDelayedTransactionHashes() method returns hashes of delayed transactions.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Delete-Delayed-Transaction">deleteDelayedTransaction</a>
</td>
<td>
deleteDelayedTransaction() method deletes a specified delayed transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Send-Delayed-Transaction">sendDelayedTransaction</a>
</td>
<td>
sendDelayedTransaction() method sends a specified delayed transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Send-Fusion-Transaction">sendFusionTransaction</a>
</td>
<td>
sendFusionTransaction() method creates and sends a fusion transaction.
</td>
</tr>
<tr>
<td>
<a class="internal present" href="/rawcoin-project/rawcoin/wiki/RPC-Wallet-%3A-Estimate-Fusion">estimateFusion</a>
</td>
<td>
estimateFusion() method allows to estimate a number of outputs that can be optimized with fusion transactions.
</td>
</tr>
</table>
        </div>
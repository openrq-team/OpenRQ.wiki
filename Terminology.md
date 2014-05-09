## Useful background definitions

<dl>
  <dt>Forward Error Correction (FEC):</dt>
  <dd>A technique for the recovery of errors in data disseminated over unreliable or noisy communication channels. The central idea is that the sender encodes the message in a redundant way by applying an error-correcting code, which allows the receiver to repair the errors.</dd>

  <dt>Erasure code:</dt>
  <dd>A FEC code with the capability to recover from losses in the communications. The data is divided into K source symbols, which are transformed in a larger number of N encoding symbols such that the original data can be retrieved from a subset of the N encoding symbols.</dd>

  <dt>Fountain code:</dt>
  <dd>A class of erasure codes with two important properties:
    <ul>
    <li>an arbitrary number of encoding symbols can be produced on the fly, simplifying the adaptation to varying loss rates;
    <li>the data can be reconstructed with high probability from any subset of the encoding symbols (of size equal to or slightly larger than the number of source symbols).
    </ul></dd>

  <dt>RaptorQ code:</dt>
  <dd>Currently, the closest solution to an ideal digital fountain code. It has the capability of achieving constant per-symbol encoding/decoding cost with an overhead near to zero.</dd>
</dl>

## En/Decoding Process Terminology

<dl>
  <dt>Symbols</dt>
  <dd>A <b>symbol</b> is the finite data unit used in the encoding and decoding processes. All symbols are the same size (e.g., <i>T</i>  bytes), because of this the last symbol of each source block may need to be padded with zeros. We can talk about source symbols (original data) and encoding symbols (which result from the encoding process), but specifically there are three types of symbols:

<ul>
    <li><b>Source symbol:</b> corresponds to a symbol of the actual original data to be transmitted. Since RaptorQ is a systematic code, these are also part of the encoding symbols;
    <li><b>Repair symbol:</b> these are encoding symbols which add the necessary redundancy to assure error recovery with high probability;
    <li><b>Padding symbols:</b> these are only used internally by the encoding and decoding processes, thus are transparent to the application/user.
</ul></dd>

  <dt>Source Blocks</dt>
  <dd>The data to be transmitted is first <i>partitioned</i> into source blocks. The encoding and decoding processes will be independent for each source block. Source block may differ in the number of source symbols (according with the partitioning algorithm used). However, when respecting the standard's suggestion, the difference will go only up to one source symbol.</dd>

  <dt>Decoding overhead</dt>
  <dd>Naturally, being RaptorQ a systematic code, if all the source symbols are received then the decoding is immediate. However, when that is not the case, the decoder will try to fill in the gaps of the missing source symbols with the received source symbols and try to recover the original data from that set of encoding symbols. Hence, the number of received repair symbols must be at least equal to the number of missing source symbols (i.e., zero symbols of overhead). However, the application may force that some amount of extra repair symbols must be received before trying to decode. These are overhead symbols. The probability of a successful decoding <b>greatly</b> increases with each extra repair symbol used. Generally one or two extra repair symbols are enough to assure a very high probability of success (10^-5 to 10^-7).</dd>
</dl>

For a visual description of terminology introduced here, please see this image below. In that example, the decoding overhead that will be used is two extra repair symbols.
![Communication using RaptorQ](https://i.imgur.com/QOSUDHX.png)

You can also get more terminology on the package description section of our [Javadoc](http://www.lasige.di.fc.ul.pt/openrq/docs/net/fec/openrq/package-summary.html#package_description).
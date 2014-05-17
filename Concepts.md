Here are the most relevant concepts related to **RaptorQ**, that a user of OpenRQ needs to be aware of. For a brief introduction to RaptorQ, visit [this wiki page](https://github.com/openrq-team/OpenRQ/wiki/What-is-RaptorQ-%3F):
- [Symbols](#-symbols)
- [Source blocks](#-source-blocks)
- [Decoding failure](#-decoding-failure)

---

#### <a name="-symbols"></a> Symbols

A symbol is the most basic data unit used in the encoding and decoding processes. All symbols are the same size, which in some cases implies that the last symbol is padded with zeros. We can talk about source symbols (original data) and encoding symbols (which result from the encoding process), but specifically there are two types of symbols:
- **Source symbols** are encoding symbols that contain the actual original data; source symbols are part of the encoding symbols as a consequence of RaptorQ being a [systematic code](https://en.wikipedia.org/wiki/Systematic_code)
- **Repair symbols** are encoding symbols which add the necessary redundancy to assure error recovery with high probability

#### <a name="-source-blocks"></a> Source blocks

The data to be transmitted is first _partitioned_ into source blocks. The encoding and decoding processes will be independent for each source block, and each source block may differ in the number of source symbols, but typically the variation is at most one source symbol.

Naturally, being RaptorQ a systematic code, if all the source symbols of a particular source block are received, then the decoding is immediate. However, when that is not the case, the decoder will try to fill in the gaps of the missing source symbols with the received repair symbols and try to recover the original data from that set of encoding symbols. Hence, the number of received repair symbols must be at least equal to the number of missing source symbols (i.e., zero _symbol overhead_). As the symbol overhead increases, so does the probability of successful decoding of a particular source block.

For a visual description of source symbols and blocks, refer to the image below.

![Communication using RaptorQ](http://openrq-team.github.io/openrq/resources/RaptorQ_diagram.png)

#### <a name="-decoding-failure"></a> Decoding failure

No matter how high the symbol overhead is, at the end of the day RaptorQ is still a probabilistic code, which means there is always a chance for the decoding process to fail on a particular source block.

Dealing with decoding failures is a task for the user of OpenRQ. Here are some strategies for handling decoding failures:
- **Request missing source symbols**. This strategy works well if there is a back channel from receivers to senders of data. Additionally, receivers may also indicate which repair symbols have been received, so that senders may transmit new ones.
- **Wait for more encoding symbols**. This strategy works well if there is no back channel (or if it would be expensive to have one) and the sender is continually transmitting encoding packets in a cyclic fashion.
- **Work with available data**. Sometimes applications, such as video streaming ones, can simply tolerate data losses (video frames for example). In these situations, the receiver may use the available data composed of the received source symbols so far.
This page describes in detail the [FEC parameters](https://github.com/openrq-team/OpenRQ/wiki/Concepts#-fec-parameters), how to create and transmit them, and shows some coding examples.

- [Introduction](#-introduction)
- [Creating FEC Parameters](#-creating-fec-parameters)
- [Transmitting FEC Parameters](#-transmitting-fec-parameters)
- [Coding examples](#-coding-examples)

### Introduction <a name="-introduction"></a>

FEC parameters consist of some values that help a receiver understanding the **format of the encoded data** transmitted by a sender, so the receiver can decode it appropriately. The parameters are:
- **source data length**: the length of the source data, in number of bytes. Since encoded data may contain extra padding bytes, this value allows a decoder to infer the real size of the decoded data.
- **symbol size**: the size of a symbol, in number of bytes. This value represents the size of an encoding symbol (source or repair), except the size of the last source symbol, which may be smaller.
- **number of source blocks**: the number of source blocks into which the source data is partitioned. Each source block is encoded/decoded independently, and not every one is divided into the same number of source symbols.
- **interleaver length**<sup>*</sup>: the number of sub-blocks per source block into which the source data is interleaved. This value influences the level of [uniform interleaving](https://en.wikipedia.org/wiki/Forward_error_correction#Interleaving) used before encoding a source block. A value of 1 means no interleaving is used, and a higher value means more interleaving per source block.

<sup>*</sup>_Currently, interleaving is disabled so the interleaver length can only be 1._

The first three FEC parameters are sufficient for a receiver to infer the **number of source symbols** in each source block.

Class [``net.fec.openrq.parameters.FECParameters``][FECParameters] (abbreviated here to ``FECParameters`` for simplicity) is a container class for the FEC parameters. It is an immutable class and only instances that contain valid parameters can be created.

### Creating FEC Parameters <a name="-creating-fec-parameters"></a>

To create an instance of ``FECParameters`` a programmer may use one of these static factory methods:
- [``FECParameters.newParameters(dataLength, symbolSize, numSourceBlocks)``][newParams]
- [``FECParameters.deriveParameters(dataLength, payloadLength, maxDecodingBlockSize)``][deriveParams]

The first method receives straight FEC parameter values. The programmer needs to explicitly indicate the symbol size and the number of source blocks.

The second method receives values that are typically available to a programmer with access to details about a communication protocol. The FEC parameters are derived from these **deriver parameters**:
- The **payload length** denotes the minimum length of a packet payload containing one encoding symbol. _It is equivalent to the symbol size parameter_.
- The **maximum size for a block decodable in working memory** is associated to limitations on the receiver's working memory for flow control purposes, for example.

### Transmitting FEC Parameters <a name="-transmitting-fec-parameters"></a>

It is possible to convert the parameters to a sequence of bytes in a specific format, and parse ``FECParameters`` instances from well defined sequences of bytes. Methods are provided to write/read the sequence of bytes using:
- **A ``byte[]``**: see [write][writeToArray] and [read][readFromArray] methods.
- **A [``ByteBuffer``][ByteBuffer]**: see [write][writeToBuf] and [read][readFromBuf] methods.
- **A [``DataOutput``][DataOutput] for writing**: see [write][writeToOut] method; use for example instances of [``DataOutputStream``][DataOutputStream] and [``ObjectOutputStream``][ObjectOutputStream].
- **A [``DataInput``][DataInput] for reading**: see [read][readFromIn] method; use for example instances of  [``DataInputStream``][DataInputStream] and [``ObjectInputStream``][ObjectInputStream].
- **A [``WritableByteChannel``][WritableByteChannel] for writing**: see [write][writeToCh] method; use for example instances of [``SocketChannel``][SocketChannel] and [``FileChannel``][FileChannel].
- **A [``ReadableByteChannel``][ReadableByteChannel] for reading**: see [read][readFromCh] method; use for example instances of [``SocketChannel``][SocketChannel] and [``FileChannel``][FileChannel].

### Coding examples <a name="-coding-examples"></a>

TODO.

<!--- links -->
[FECParameters]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html

[newParams]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#newParameters(long,%20int,%20int)

[deriveParams]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#deriveParameters(long,%20int,%20int)

[writeToArray]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(byte[],%20int)

[readFromArray]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#parse(byte[],%20int)

[ByteBuffer]: http://docs.oracle.com/javase/7/docs/api/java/nio/ByteBuffer.html

[writeToBuf]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(java.nio.ByteBuffer)

[readFromBuf]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#parse(java.nio.ByteBuffer)

[DataOutput]: http://docs.oracle.com/javase/7/docs/api/java/io/DataOutput.html

[writeToOut]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(java.io.DataOutput)

[DataOutputStream]: http://docs.oracle.com/javase/7/docs/api/java/io/DataOutputStream.html

[ObjectOutputStream]: http://docs.oracle.com/javase/7/docs/api/java/io/ObjectOutputStream.html

[DataInput]: http://docs.oracle.com/javase/7/docs/api/java/io/DataInput.html

[readFromInt]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#readFrom(java.io.DataInput)

[DataInputStream]: http://docs.oracle.com/javase/7/docs/api/java/io/DataInputStream.html

[ObjectInputStream]: http://docs.oracle.com/javase/7/docs/api/java/io/ObjectInputStream.html

[WritableByteChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/WritableByteChannel.html

[writeToCh]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(java.nio.channels.WritableByteChannel)

[SocketChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/SocketChannel.html

[FileChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/FileChannel.html

[ReadableByteChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/ReadableByteChannel.html

[readFromCh]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#readFrom(java.nio.channels.ReadableByteChannel)


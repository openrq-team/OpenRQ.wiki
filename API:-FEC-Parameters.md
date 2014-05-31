This page describes in detail the [FEC parameters](https://github.com/openrq-team/OpenRQ/wiki/Concepts#-fec-parameters), how to create and transmit them, and shows some coding examples.

Class [``net.fec.openrq.parameters.FECParameters``][FECParameters] (abbreviated here to ``FECParameters`` for simplicity) is a container class for the FEC parameters. It is an **immutable** class and only instances that contain valid parameters can be created.

- [Creating FEC Parameters](#-creating-fec-parameters)
- [Transmitting FEC Parameters](#-transmitting-fec-parameters)
- [Coding examples](#-coding-examples)

---

### Creating FEC Parameters <a name="-creating-fec-parameters"></a>

To create an instance of ``FECParameters`` you may use one of these static factory methods:
- [``FECParameters.newParameters(dataLength, symbolSize, numSourceBlocks)``][newParams]

 In this method you need to explicitly indicate the symbol size and the number of source blocks.
- [``FECParameters.deriveParameters(dataLength, payloadLength, maxDecodingBlockSize)``][deriveParams]

 In this method the FEC parameters are derived from the provided **deriver parameters**, which are values typically present in communication protocols:
 - The **payload length** denotes the minimum length of a packet payload containing one encoding symbol. _It is equivalent to the symbol size parameter_.
 - The **maximum size for a block decodable in working memory** is associated to limitations on the receiver's working memory for flow control purposes, for example.

> **Hint:** _Use the first method if you need to control the number of source blocks your data is partitioned into. Use the second method if you need to upper bound the decoder working memory per source block._

### Transmitting FEC Parameters <a name="-transmitting-fec-parameters"></a>

It is possible to convert the parameters to a sequence of bytes in a specific format, and parse ``FECParameters`` instances from well defined sequences of bytes. Methods are provided to write/read the sequence of bytes using:
- **A ``byte[]``**: see [write][writeToArray] and [read][readFromArray] methods.
- **A [``ByteBuffer``][ByteBuffer]**: see [write][writeToBuf] and [read][readFromBuf] methods.
- **A [``DataOutput``][DataOutput]**: see [write][writeToOut] method; use for example instances of [``DataOutputStream``][DataOutputStream].
- **A [``DataInput``][DataInput]**: see [read][readFromIn] method; use for example instances of  [``DataInputStream``][DataInputStream].
- **A [``WritableByteChannel``][WritableByteChannel]**: see [write][writeToCh] method; use for example instances of [``SocketChannel``][SocketChannel].
- **A [``ReadableByteChannel``][ReadableByteChannel]**: see [read][readFromCh] method; use for example instances of [``SocketChannel``][SocketChannel].

### Coding examples <a name="-coding-examples"></a>

##### Creating an instance of ``FECParameters`` using fixed values for the payload length and maximum decoding block size:
```java
import static net.fec.openrq.parameters.ParameterChecker.maxAllowedDataLength;
import static net.fec.openrq.parameters.ParameterChecker.minDataLength;

// ...

// Fixed value for the payload length
private static final int PAY_LEN = 1500 - 20 - 8; // UDP-Ipv4 payload length

// Fixed value for the maximum decoding block size
private static final int MAX_DEC_MEM = 8 * 1024 * 1024; // 8 MiB

// The maximum allowed data length, given the parameters above
public static final long MAX_DATA_LEN = maxAllowedDataLength(PAY_LEN, MAX_DEC_MEM);

/**
 * Returns FEC parameters given a data length.
 *
 * @param dataLen
 *            The length of the source data
 *
 * @return a new instance of <code>FECParameters</code>
 * @throws IllegalArgumentException
 *                If the provided data length is non-positive or surpasses
 *                <code>MAX_DATA_LEN</code>
 */
public static FECParameters getParameters(long dataLen) {
    if (dataLen < minDataLength())
        throw new IllegalArgumentException("data length is too small");
    if (dataLen > MAX_DATA_LEN)
        throw new IllegalArgumentException("data length is too large");

    return FECParameters.deriveParameters(dataLen, PAY_LEN, MAX_DEC_MEM);
}
```
In this example, we are deriving FEC parameters by fixing the payload length and the maximum decoder memory. For a symbol size of (1500 - 20 - 8) bytes and a maximum decoder memory of (8 * 1024 * 1024) bytes, the maximum allowed data length is 2145681408 bytes, or 1,99 GiB.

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

[DataInput]: http://docs.oracle.com/javase/7/docs/api/java/io/DataInput.html

[readFromIn]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#readFrom(java.io.DataInput)

[DataInputStream]: http://docs.oracle.com/javase/7/docs/api/java/io/DataInputStream.html

[WritableByteChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/WritableByteChannel.html

[writeToCh]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(java.nio.channels.WritableByteChannel)

[SocketChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/SocketChannel.html

[ReadableByteChannel]: http://docs.oracle.com/javase/7/docs/api/java/nio/channels/ReadableByteChannel.html

[readFromCh]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#readFrom(java.nio.channels.ReadableByteChannel)


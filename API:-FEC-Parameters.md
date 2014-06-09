This page describes in detail the [FEC parameters](https://github.com/openrq-team/OpenRQ/wiki/Concepts#-fec-parameters), how to create and transmit them, and shows some coding examples.

- [Main classes](#main-classes-)
- [Creating FEC Parameters](#creating-fec-parameters-)
- [Transmitting FEC Parameters](#transmitting-fec-parameters-)
- [Coding examples](#coding-examples-)

---

### Main Classes <a name="main-classes-"></a>

Class [``net.fec.openrq.parameters.FECParameters``][FECParameters] (abbreviated here to ``FECParameters`` for simplicity) is a container class for the FEC parameters. It is an **immutable** class and only instances that contain valid parameters can be created.

### Creating FEC Parameters <a name="creating-fec-parameters-"></a>

To create an instance of ``FECParameters`` you can use one of these static factory methods:
- [``FECParameters.newParameters(dataLength, symbolSize, numSourceBlocks)``][newParams]

 In this method you need to explicitly indicate the symbol size and the number of source blocks.
- [``FECParameters.deriveParameters(dataLength, payloadLength, maxDecodingBlockSize)``][deriveParams]

 In this method the FEC parameters are derived from the provided **deriver parameters**, which are values typically present in communication protocols:
 - The **payload length** denotes the minimum length of a packet payload containing one encoding symbol. _It is equivalent to the symbol size parameter_.
 - The **maximum size for a block decodable in working memory** is associated to limitations on the receiver's working memory for flow control purposes, for example.

> **Hint:** _Use the first method if you need to control the number of source blocks your data is partitioned into. Use the second method if you need to upper bound the decoder working memory per source block._

### Transmitting FEC Parameters <a name="transmitting-fec-parameters-"></a>

It is possible to convert the parameters to a sequence of bytes in a specific format, and parse ``FECParameters`` instances from well defined sequences of bytes. Methods are provided to write/read the sequence of bytes using a:
- **``byte[]``**: see [conversion][asArray], [write][writeToArray] and [read][readFromArray] methods.
- **[``ByteBuffer``][ByteBuffer]**: see [conversion][asBuffer], [write][writeToBuf] and [read][readFromBuf] methods.
- **[``DataOutput``][DataOutput]**: see [write][writeToOut] method; use for example instances of [``DataOutputStream``][DataOutputStream].
- **[``DataInput``][DataInput]**: see [read][readFromIn] method; use for example instances of  [``DataInputStream``][DataInputStream].
- **[``WritableByteChannel``][WritableByteChannel]**: see [write][writeToCh] method; use for example instances of [``SocketChannel``][SocketChannel].
- **[``ReadableByteChannel``][ReadableByteChannel]**: see [read][readFromCh] method; use for example instances of [``SocketChannel``][SocketChannel].

### Coding examples <a name="coding-examples-"></a>

##### Creating an instance of ``FECParameters`` using fixed values for the payload length and maximum decoding block size
```java
import static net.fec.openrq.parameters.ParameterChecker.maxAllowedDataLength;
import static net.fec.openrq.parameters.ParameterChecker.minDataLength;
import net.fec.openrq.parameters.FECParameters;


public class MyParameters {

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
     * @return a new instance of <code>FECParameters</code>
     * @throws IllegalArgumentException
     *             If the provided data length is non-positive or surpasses
     *             <code>MAX_DATA_LEN</code>
     */
    public static FECParameters getParameters(long dataLen) {

        if (dataLen < minDataLength())
            throw new IllegalArgumentException("data length is too small");
        if (dataLen > MAX_DATA_LEN)
            throw new IllegalArgumentException("data length is too large");

        return FECParameters.deriveParameters(dataLen, PAY_LEN, MAX_DEC_MEM);
    }
}
```
In this example we use a fixed value for the payload length for simplicity and it corresponds to the maximum payload length for a IP/UDP packet that avoids IP fragmentation in most cases (1500 bytes is the MTU for Ethernet v2). We enforce a limit on the working memory that is expended at the receiver for each source block being decoded, by using a fixed value for the the maximum decoding block size.

Since FEC parameters are bounded, there is a maximum length for the source data given a payload length and maximum decoding block size. For a payload length of 1472 bytes and a maximum decoding block size of 8 388 608 bytes, the maximum allowed data length is 2 145 681 408 bytes, or 1.99 GiB.
<br/>
<br/>
<br/>
##### Creating an instance of ``FECParameters`` using a fixed value for the symbol size and a minimum value for the number of source blocks
```java
import static net.fec.openrq.parameters.ParameterChecker.maxAllowedDataLength;
import static net.fec.openrq.parameters.ParameterChecker.minAllowedNumSourceBlocks;
import static net.fec.openrq.parameters.ParameterChecker.minDataLength;
import net.fec.openrq.parameters.FECParameters;


public class MyParameters {

    // Fixed value for the symbol size
    private static final int SYMB_SIZE = 1500 - 20 - 8; // UDP-Ipv4 payload length

    // The maximum allowed data length, given the parameter above
    public static final long MAX_DATA_LEN = maxAllowedDataLength(SYMB_SIZE);


    /**
     * Returns FEC parameters given a data length.
     * 
     * @param dataLen
     *            The length of the source data
     * @return a new instance of <code>FECParameters</code>
     * @throws IllegalArgumentException
     *             If the provided data length is non-positive or surpasses
     *             <code>MAX_DATA_LEN</code>
     */
    public static FECParameters getParameters(long dataLen) {

        if (dataLen < minDataLength())
            throw new IllegalArgumentException("data length is too small");
        if (dataLen > MAX_DATA_LEN)
            throw new IllegalArgumentException("data length is too large");

        int numSBs = minAllowedNumSourceBlocks(dataLen, SYMB_SIZE);
        return FECParameters.newParameters(dataLen, SYMB_SIZE, numSBs);
    }
}
```
In this example we use a fixed value for the symbol size for simplicity and it corresponds to the maximum payload length for a IP/UDP packet that avoids IP fragmentation in most cases (1500 bytes is the MTU for Ethernet v2). We also make sure that the least possible number of source blocks is used, in order to maximize the number of source symbols in each block, which maximizes the efficiency of the RaptorQ code.

Since FEC parameters are bounded, there is a maximum length for the source data given a symbol size. For a symbol size of 1472 bytes, the maximum allowed data length is 21 658 752 000 bytes, or 19.79 GiB.
<!--- links -->
[FECParameters]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html

[newParams]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#newParameters(long,%20int,%20int)

[deriveParams]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#deriveParameters(long,%20int,%20int)

[asArray]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#asArray()

[writeToArray]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#writeTo(byte[],%20int)

[readFromArray]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#parse(byte[],%20int)

[ByteBuffer]: http://docs.oracle.com/javase/7/docs/api/java/nio/ByteBuffer.html

[asBuffer]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/parameters/FECParameters.html#asBuffer()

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
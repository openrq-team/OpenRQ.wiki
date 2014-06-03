This page describes in detail how to create and use encoders for [source data](https://github.com/openrq-team/OpenRQ/wiki/Concepts#-source-data).

Class [``net.fec.openrq.encoder.SourceBlockEncoder``][SourceBlockEncoder] (abbreviated here to ``SourceBlockEncoder`` for simplicity) provides the interface for encoding individual [source blocks](https://github.com/openrq-team/OpenRQ/wiki/Concepts#-source-blocks).

Class [``net.fec.openrq.encoder.DataEncoder``][DataEncoder] (abbreviated here to ``DataEncoder`` for simplicity) provides the interface for accessing ``SourceBlockEncoder`` instances.

Class [``net.fec.openrq.OpenRQ``][OpenRQ] (abbreviated here to ``OpenRQ`` for simplicity) provides static factory methods for creating ``DataEncoder`` instances.

---

### Creating data encoders <a name="-creating-data-encoders"></a>

You can create an instance of ``DataEncoder`` from a:
- **byte[]**: call one of these static factory methods:
 - [``OpenRQ.newEncoder(array, parameters)``][newEncoder]
 - [``OpenRQ.newEncoder(array, offset, parameters)``][newEncoderOff]

### Accessing source block encoders <a name="-accessing-source-block-encoders"></a>

You can access ``SourceBlockEncoder`` instances from a ``DataEncoder`` object ``dataEnc`` by:
- **retrieving individual instances**: [``dataEnc.sourceBlock(sourceBlockNumber)``][sourceBlock]
- **traversing all instances**: [``dataEnc.sourceBlockIterable()``][sourceBlockIterable]

### Coding examples <a name="-coding-examples"></a>

##### Creating an instance of ``DataEncoder`` using an array of bytes
```java
import net.fec.openrq.ArrayDataEncoder;
import net.fec.openrq.OpenRQ;
import net.fec.openrq.parameters.FECParameters;


public class MyEncoders {

    /**
     * Returns an encoder for data inside an array of bytes.
     * 
     * @param data
     *            An array of bytes
     * @param fecParams
     *            FEC parameters associated to the encoded data
     * @return an instance of <code>ArrayDataEncoder</code>
     */
    public static ArrayDataEncoder getEncoder(byte[] data, FECParameters fecParams) {

        return OpenRQ.newEncoder(data, fecParams);
    }

    /**
     * Returns an encoder for data inside an array of bytes.
     * 
     * @param data
     *            An array of bytes
     * @param off
     *            The starting index of the data
     * @param fecParams
     *            FEC parameters associated to the encoded data
     * @return an instance of <code>ArrayDataEncoder</code>
     */
    public static ArrayDataEncoder getEncoder(byte[] data, int off, FECParameters fecParams) {

        return OpenRQ.newEncoder(data, off, fecParams);
    }
}
```
In this example we provide two methods for creating instances of [``ArrayDataEncoder``][ArrayDataEncoder], which is a subclass of ``DataEncoder`` that encodes data from an array of bytes. Calling the first method is equivalent to calling the second method with a zero offset.

_Note that an array of bytes cannot have more than ``Integer.MAX_VALUE`` (2 147 483 647) bytes, so the data length in the FEC parameters must not exceed this value._
<br/>
<br/>
<br/>
##### Encoding all source blocks, sequentially
```java
import net.fec.openrq.encoder.DataEncoder;
import net.fec.openrq.encoder.SourceBlockEncoder;


public class MyEncoders {

    /**
     * Encodes all source blocks from a data encoder, sequentially.
     * 
     * @param dataEnc
     *            A data encoder
     */
    public static void encodeData(DataEncoder dataEnc) {

        for (SourceBlockEncoder sbEnc : dataEnc.sourceBlockIterable()) {
            encodeSourceBlock(sbEnc);
        }
    }

    private static void encodeSourceBlock(SourceBlockEncoder sbEnc) {

        // encode the source block
    }
}
```
<!--- links -->
[SourceBlockEncoder]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/encoder/SourceBlockEncoder.html

[DataEncoder]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/encoder/DataEncoder.html

[OpenRQ]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/OpenRQ.html

[newEncoder]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/OpenRQ.html#newEncoder(byte[],%20net.fec.openrq.parameters.FECParameters)

[newEncoderOff]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/OpenRQ.html#newEncoder(byte[],%20int,%20net.fec.openrq.parameters.FECParameters)

[sourceBlock]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/encoder/DataEncoder.html#sourceBlock(int)

[sourceBlockIterable]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/encoder/DataEncoder.html#sourceBlockIterable()

[ArrayDataEncoder]: http://openrq-team.github.io/openrq/docs/net/fec/openrq/ArrayDataEncoder.html
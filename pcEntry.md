**Space for the submission of the pc-is-a-legitimate-child-of-entry-after-all ticket**
## Quick links
* https://github.com/LingSIG/TEI/tree/dictionaries   - our work space, to become a pull request

## Synopsis
Introducing the `<pc>` element as a child of `<entry>` would make it possible to maintain the rigid entry schema in retro-digitized dictionaries, the focus of the TEI Lex0 group.

## Example

```xml
  <entryFree xml:id="VSK.SR.дангубица" sortKey="дангубица">
                    <form type="lemma">
                        <orth norm="дангубица">да̀нгубица</orth>
                    </form>, <gramGrp>
                        <pos norm=”f">f.</gram>
                    </gramGrp>
```
the comma separating form from gramGrp is the only thing that forces the encoder to entryFree. 

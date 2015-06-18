# Codecs #

You can use the classes of the package de.up.ling.irtg.codec to read and write various objects from and to a variety of file formats. An *input codec* will read a string representation of some object from a file (or some other input stream) and return the object, whereas an *output codec* will encode an object as a string representation and write it to a file (or some other output stream).

For reference, here are the codecs that are currently defined in Alto. Each line lists the class defining the codec, the kind of object that this codec will encode or decode, and a short description.

## Input codecs ##

Codec class | Object type | Description |
-----------------------------------------
IrtgInputCodec | InterpretedTreeAutomaton | Standard input codec for IRTGs
PcfgIrtgInputCodec | InterpretedTreeAutomaton | Reads a PCFG as an IRTG
BolinasHrgInputCodec | InterpretedTreeAutomaton | Reads HRG grammars for the Bolinas parser as IRTGs
TemplateIrtgInputCodec | TemplateInterpretedTreeAutomaton | Template IRTG
TreeAutomatonInputCodec | TreeAutomaton | Standard input codec for tree automata
TiburonTreeAutomatonInputCodec | TreeAutomaton | Reads a tree automaton in Tiburon format
BottomUpTreeAutomatonInputCodec | TreeAutomaton | Reads bottom-up tree automata (Hanneforth style)
IsiAmrInputCodec | SGraph | Reads graphs in the ISI AMR-Bank format


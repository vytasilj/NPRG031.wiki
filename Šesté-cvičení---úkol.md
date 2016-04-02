Na šestém cvičení jsme si ukazovali StreamReader, StreamWriter, Stream a třídy kolem těchto tříd.
[http://www.dotnetperls.com/streamreader](http://www.dotnetperls.com/streamreader)<br/>
[https://msdn.microsoft.com/cs-cz/library/system.io.streamreader(v=vs.110).aspx](https://msdn.microsoft.com/cs-cz/library/system.io.streamreader(v=vs.110).aspx)<br/>


### Domácí cvičení:
**Deadline: 18.04.2016 00:00**<br/>
Je nutné naimplementovat B-strom (více info [zde](http://ktiml.ms.mff.cuni.cz/~hric/vyuka/alg/ads1pr.pdf)). V repozitáři je to v adresáři *Lesson06\Trees*. Je připraven interface ITree a třída BTree, kterou je potřeba doimplementovat. Následně je potřeba dopsat interface ITreeNode a třídy BTreeNode a ValueNode.

Pokud budete potřebovat další třídy, klidně si je vytvořte. Jen mi je pak nezapomeňte poslat.

Posílejte mi jen .cs soubory, nebudete pak mít problémy s odesláním mailu.

V případě nejasností mě kontaktujte.

BTreeNode by mohl vypadat například takto:<br/>
BTreeNode<br/>
{<br/>
  seznam potomků;<br/>
  seznam hodnot;<br/>
}.<br/>
Ale může implementován i jinak.
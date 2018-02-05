## Contents

1. [Dynamic connectivity]()


## Dynamic connectivity
* Given a set of N objs
  * Union Command: connects two objs
  * Find/Connected Querry: is there a path connecting the two objects?

![dynamic_connectivity](Images\fig1.PNG)

## Modeling the connections
Connected components. Maximal set of objects that are mutually
connected.
![fig2](Images\fig2.PNG)

## Implementing the operations
**Find query.** Check if two objects are in the same component.

**Union command.** Replace components containing two objects
with their union.
![fig3](Images\fig3.PNG)

## Union-find data type (API)
![fig4](Images\fig4.PNG)

## Dynamic-connectivity client
* Read in number of objects N from standard input.
* Repeat:
  * read in pair of integers from standard input
  * if they are not yet connected, connect them and print out pair

```java

  public static void main(String[] arg)
  {
    System.out.println("Heennnlo");
    int N = StdIn.readInt();
    UF uf = new UF(N);
    while (!StdIn.isEmpty())
    {
      int p = StdIn.readInt();
      int q = StdIn.readInt();
      if (!uf.connected(p, q))
      {
        uf.union(p, q);
        StdOut.println(p + " " + q);
      }
    }
  }
```
![fig5](Images\fig5.PNG)

## Quick find(eager approach)  
**Data structure.**  
* Integer array `id[] `of length `N`.
* Interpretation: p and q are connected iff they have the same id.

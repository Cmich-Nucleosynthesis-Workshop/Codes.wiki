In directory /work/input there is a file with the data we downloaded. That is the file `my_net.xml`

The format if the file is <tag>datum</tag>

The tags are nested according to a "schema" (for more information on the xml input, see the technical report "XML Input to libnucnet" at the libnucnet [Home page](https://sourceforge.net/p/libnucnet/home/Home/)) that goes like this:

***

<nuclear_network>
* <nuclide_data>
* <nuclide_data>
* <nuclide_data>
.

.

.

* </nuclide_data>
* <reaction_data>
.

.

.
* </reaction_data>
.

.

.

</nuclear_network>

***
The schema includes a number of checks on the validity of the data that are performed every time the calculation runs. The checks include charge conservation, lepton number conservation, as well as the validity of other physical quantities. If your my_net.xml file has accidentally a negative mass, the code will not let you run and will spit out an error.

### How to change reaction rates in the network.

You can use the `--rate_mod` option in the response file to change a number rates by a factor.

Examples:

`--rate_mod "{[(a=1)or(z>=30 and z<=50)];[reactant='n' and product='gamma'];100}"`

 Will change the (n,gamma) reaction rate for all nuclei with 30<=Z<=50 by a factor of a 100.

If you need to change a certain reaction by a factor you can do for example 37Cl(a,n):
`--rate_mod "{[(z<=30)]; [reactant='cl37' and reactant='he4' and product='n']; 100}"`

But in case this reaction can not be found, you can also add the inverse one and then it multiplies both by the same factor
`--rate_mod "{[(z<=30)]; [(reactant='cl37' and reactant='he4' and product='n') or (reactant ='n' and product='he4' and product='cl37')]; 100}"`

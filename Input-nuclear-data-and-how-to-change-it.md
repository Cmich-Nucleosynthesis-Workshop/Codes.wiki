In directory /work/input there is a file with the data we downloaded. That is the file `my_net.xml`

The format if the file is <tag>datum</tag>

The tags are nested according to a "schema" that goes like this:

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
The schema includes a number of checks on the validity of the data that are performed everytime the calculation runs. The checks include charge conservation, lepton number conservation, as well as the validity of other physical quantities. If your my_net.xml file has accidentally a negative mass, the code will not let you run and will spit out an error.

### How to change reaction rates in the network.

You can use the `--rate_mod` option in the response file to change a number rates by a factor.

Example:

`--rate_mod "[(a=1)or(z>=30 and z<=50)];[reactant='n' and product='gamma'];100}`

 Will change the (n,gamma) reaction rate for all nuclei with 30<=Z<=50 by a factor of a 100.


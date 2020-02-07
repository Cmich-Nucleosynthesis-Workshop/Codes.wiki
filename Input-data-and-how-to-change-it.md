In directory /work/input there is a file with the data we downloaded. That is the file `my_net.xml`

The format if the file is <tag>datum</tag>

The tags are nested according to a "schema" that goes like this:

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

You can use the `--rate_mod` option in the response file to change a rate by a factor.
example:

`--rate_mod "[(a=1)or(z>=30 and z<=50)];[reactant='n' and product='gamma'];100}` 
In directory /work/input there is a file with the data we downloaded. That is my_net.xm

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


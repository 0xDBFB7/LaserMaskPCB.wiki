One of the main difficulties in producing PCBs at home is the necessity of plating vias. There's a few existing options:

* Via rivets. Really tedious.
* Electroless plating, a la Ben Krasnow. An excellent option, except (for me at least) the disposal of formaldehyde-containing waste. There appear to be some formaldehyde-free options, like glyoxylic acid, but they involve a bit more work than I'm willing to put in.
* Sticking bits of wire through and soldering them on both sides.

So, what do we do? I experimented with simply reflowing solder paste in a drilled hole, in an attempt to bridge the two copper layers; however, the result was usually that the solder just leaked out the bottom. In a few situations, with low L/D holes, the surface tension was sufficient to keep the solder in place, but it wasn't a particularly reliable method.

You might think - as I did - that laser soldering requires high power lasers - especially since solder would seem to be a worst-case scenario, what with its reflectivity and whatnot. However, I stumbled across a paper on laser soldering piezo ceramics with a 20-watt co2 laser, and tried the process with my 2.5W diode laser. It works brilliantly - pun intended.

Since most of the best solutions involve lasers.

### Laser test 1

I drilled 3 holes in three test coupons: 0.4, 0.6 and 0.8mm. I then ignored everything except 0.4mm. I verified that the top and bottom of all three were not connected.

For this test I used an Eleksmaker A3 2.5W 405nm laser, and I controlled it with the amazing program LaserWeb4. 

####WARNING#### The laser goggles that come with the Eleksmaker are useless and will not protect your eyes to any degree. I bought a few of DragonLasers' LSG02 goggles; at the time

I made up a 4x4mm raster scan pattern and a 1mm paste stencil. I used 0.9mm thick FR4; previous testing had shown that hole aspect ratio is pretty critical.

I first tried simply filling the hole with solder paste; applying a drop and then squeegeeing it into the holes. I then raster scanned the laser over the hole:

* 500mm/min, 25%: Nothing happened.
* 200mm/min, 100%: Solder melted, but not conglomerated yet.
* 100mm/min, 100%: Solder more consolidated.

 The thermal mass of the copper below the soldered section seems to be important.



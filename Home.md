Welcome to the ucvm_plotting wiki!
[[images/ucvm_plotting_logo.png]]

* make_plots.py - A test script that generates a series of cross section plots for each supported model and one horizontal slice for cvmh

* make_bicolor_plots.py - A test script that create elevation cross sections and cross sections plots and also horizontal plots with different gating threshold to showcase the bicolor color scale
* make_density_plots.py - A test script that generates grid with material properties and make density plots for different model
* make_norcal_plots.py - A test script that creates horizontal map plots of varying depth from 0m to 4000m with cencal,cca,cvmsi
* make_scatter_plots.py - A test script that generates grid with material properties and make scatter plots for different models

#### make_plots.py Results

This script produces a plot for each cvm:

<pre>
./plot_horizontal_slice.py -b 30.5,-126.0 -u 42.5,-112.5 -s 0.05 -e 0.0 -d poisson -a s -c cs173h -o cs173h_poisson_map.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cs173h_poisson_map.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cs173h_poisson_map.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmh -o cross-cvmh.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmh.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmh.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms -o cross-cvms.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmsi -o cross-cvmsi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmsi.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms5 -o cross-cvms5.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms5.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c 1d -o cross-1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c bbp1d -o cross-bbp1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-bbp1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cencal -o cross-cencal.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cencal.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cca -o cross-cca.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cca.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmh -o horizontal-cvmh.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmh.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmh.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms -o horizontal-cvms.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmsi -o horizontal-cvmsi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmsi.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms5 -o horizontal-cvms5.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms5.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c 1d -o horizontal-1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c bbp1d -o horizontal-bbp1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-bbp1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cencal -o horizontal-cencal.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cencal.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cca -o horizontal-cca.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cca.png)


#### make_bicolor_plot.py Result

The following commands will produce plots in bi-color colormap with user selected gating point (default is 2500m)

<pre>
./plot_cross_section.py -b 35.21,-121 -u 35.21,-118 -c cca -s 0 -e 5000 -v 100 -h 1000 -g 2.5 -a b -d vs -o cross_section_cca_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cca_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cca_bi.png)

<pre>
./plot_elevation_cross_section.py -b 35.21,-121 -u 35.21,-118 -h 1000 -v -100 -d vs -c cca -a b -s 1000 -e -4000 -g 2.5 -o cross_section_elevation_cca_b.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_elevation_cca_b.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_elevation_cca_bi.png)

<pre>
./plot_cross_section.py -c cvmh -s 0 -e 5000 -v 100 -h 1000 -g 2.5 -a b -d vs -b 35.21,-121 -u 35.21,-118 -o cross_section_cvmh_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cvmh_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_cvmh_bi.png)

<pre>
./plot_horizontal_slice.py -b 34.21,-121.0 -u 36.21,-118 -s 0.05 -e 200 -d vs -a b -c cca -o horizontal_cca_vs_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/horizontal_cca_vs_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/horizontal_cca_vs_bi.png)
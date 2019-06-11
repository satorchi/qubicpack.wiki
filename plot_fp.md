# Plot all TES curves on a map of the focal plane
This function allows you to plot the timeline curves, I-V curves, or whatever on a plot of the TES locations in the focal plane.


*plot_fp* takes a single argument which is a dictionary containing the following keywords:

```
     'ASIC<n>' : the array of NPIXELS curves
     'ASIC<n> x-axis' : x-axis (use this to plot bias curves)
     'ASIC<n> bg' : the value to determine the background colour
     'ASIC<n> good' : an array of bool for each TES (good or not)
     'obsdate' : observation date (datetime object)
     'title' : plot title
     'subtitle' : plot subtitle
     'lutmin' : min value for colour look up table
     'lutmax' : max value for colour look up table
     'pngname' : name of file for saving the plot
```

for example, to plot the I-V curves with background colour according to turnover voltage:

```
a=qubicfp()
a.read_qubicstudio_dataset('2019/2019-05-28/2019-05-28_11.52.06__IV-382mK/')
a.plot_timeline(93,1) # plot the timeline for TES 93 of ASIC 1
a.plot_timeline(93,2) # plot the timeline for TES 93 of ASIC 2

# setup the arguments for plotfp()
args={}
args['ASIC1']=a.asic_list[0].adu
args['ASIC1 bg']=a.asic_list[0].turnover()
args['ASIC1 good']=a.asic_list[0].is_good_iv()
args['ASIC1 x-axis']=a.asic_list[0].vbias

args['ASIC2']=a.asic_list[1].adu
args['ASIC2 bg']=a.asic_list[1].turnover()
args['ASIC2 good']=a.asic_list[1].is_good_iv()
args['ASIC2 x-axis']=a.asic_list[1].vbias

# and make the plot
plot_fp(args)
```

but note that the above is already implemented in the class method, for example the following will produce the same plot:

```
a.plot_iv_focalplane()
```

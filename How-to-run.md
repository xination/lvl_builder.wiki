Since lvl_builder uses <a href="http://plasma-gate.weizmann.ac.il/Grace/">xmgrace</a>to plot, xmgrace has to be installed. This script works for both Python2.7 or Python3.X. Run linux command <code>chmod 755 ./lvl_builder.py</code> to make the file executable. <br> <br>

 <code>./lvl_builder.py inputfile [fine_control_paramter_file] [ouput] </code>
 <br>


The "fine_control_paramter_file" and "output" are optional arguments.<br>
By default, it reads in "fineParameter.txt" file, and the default output is output.ps.
<br><br>
for example: <br> 
<b>./lvl_builder &nbsp; demo_general_properties.txt &nbsp;   fineParameter.txt</b>
<br>
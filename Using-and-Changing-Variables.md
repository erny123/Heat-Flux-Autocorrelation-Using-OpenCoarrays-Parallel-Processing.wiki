You will need to change variables such as the total amount of time steps and the file to read from. 

This is simple and just need to follow some steps:

* In line 5, change the dimensions for Jx and Jxm

  `real, dimension(20000000):: Jx, Jxm`

* In line 7, depending on how your input data file is you will need to skip first few lines (headers). To specify lines just change the value of skip_lines

  `integer:: skip_lines = 4`

* In line 13 you will need to change the name of your file

  `open(10, file='DiamHeat.log', status='old')`

* in line 17, you need to change the total loop number for reading to correspond with the dimensions of Jx in line 5

  `do i = 1, 20000000`

* in line 42 you need to change the total loop number (in the unedited file it is 2000000 which corresponds to 2 ns total correlation time) to correspond with whatever total correlation time you want.

  `do j = 0, 2000000/proc_num`
  
# Makefile and a sample job script
- Makefile and a sample job script of OpenMX are in /home/public/openmx/sample

# runtest result of OpenMX
```
# 1node, 32 MPI, 4 threads
# Intel oneAPI + Intel MPI + Intel MKL
# runtest.result 

   1  input_example/Benzene.dat        Elapsed time(s)=    2.05  diff Utot= 0.000000000026  diff Force= 0.000000000003
   2  input_example/C60.dat            Elapsed time(s)=    4.05  diff Utot= 0.000000000005  diff Force= 0.000000000001
   3  input_example/CO.dat             Elapsed time(s)=    5.26  diff Utot= 0.000000000046  diff Force= 0.000000002349
   4  input_example/Cr2.dat            Elapsed time(s)=    4.54  diff Utot= 0.000000000724  diff Force= 0.000000000102
   5  input_example/Crys-MnO.dat       Elapsed time(s)=    7.00  diff Utot= 0.000000000002  diff Force= 0.000000000061
   6  input_example/GaAs.dat           Elapsed time(s)=   14.30  diff Utot= 0.000000000010  diff Force= 0.000000000001
   7  input_example/Glycine.dat        Elapsed time(s)=    2.07  diff Utot= 0.000000000001  diff Force= 0.000000000000
   8  input_example/Graphite4.dat      Elapsed time(s)=    1.60  diff Utot= 0.000000000011  diff Force= 0.000000000012
   9  input_example/H2O-EF.dat         Elapsed time(s)=    2.03  diff Utot= 0.000000000000  diff Force= 0.000000000003
  10  input_example/H2O.dat            Elapsed time(s)=    1.75  diff Utot= 0.000000000000  diff Force= 0.000000000501
  11  input_example/HMn.dat            Elapsed time(s)=    3.78  diff Utot= 0.000000000151  diff Force= 0.000000000003
  12  input_example/Methane.dat        Elapsed time(s)=    1.52  diff Utot= 0.000000000002  diff Force= 0.000000000001
  13  input_example/Mol_MnO.dat        Elapsed time(s)=    2.66  diff Utot= 0.000000000370  diff Force= 0.000000000011
  14  input_example/Ndia2.dat          Elapsed time(s)=    1.93  diff Utot= 0.000000000000  diff Force= 0.000000000001

Total elapsed time (s)       54.54
```

# runtestL3 result of OpenMX

```
# 8node, 256 MPI, 4 threads
# Intel oneAPI + Intel MPI + Intel MKL
# runtestL3.result 

   1  large3_example/5_5_13COb2.dat    Elapsed time(s)=   18.10  diff Utot= 0.000000002089  diff Force= 0.000000005767
   2  large3_example/C1000.dat         Elapsed time(s)=   94.72  diff Utot= 0.000000000353  diff Force= 0.000000077706
   3  large3_example/C60.dat           Elapsed time(s)=    2.49  diff Utot= 0.000000000006  diff Force= 0.000000000001
   4  large3_example/CG15c.dat         Elapsed time(s)=   31.85  diff Utot= 0.000000003430  diff Force= 0.000000000859
   5  large3_example/Crys-MnO.dat      Elapsed time(s)=    3.97  diff Utot= 0.000000000119  diff Force= 0.000000000774
   6  large3_example/DIA512-1.dat      Elapsed time(s)=    8.15  diff Utot= 0.000000000265  diff Force= 0.000000004739
   7  large3_example/Fe1000.dat        Elapsed time(s)=   88.97  diff Utot= 0.000000001601  diff Force= 0.000000971875
   8  large3_example/GEL.dat           Elapsed time(s)=    7.89  diff Utot= 0.000000000960  diff Force= 0.000000004689
   9  large3_example/GFRAG.dat         Elapsed time(s)=    5.22  diff Utot= 0.000000001731  diff Force= 0.000000001403
  10  large3_example/GGFF.dat          Elapsed time(s)=   60.49  diff Utot= 0.000000000086  diff Force= 0.000000000089
  11  large3_example/MCCN.dat          Elapsed time(s)=   27.16  diff Utot= 0.000000003610  diff Force= 0.000000007978
  12  large3_example/Mn12_148_F.dat    Elapsed time(s)=   10.03  diff Utot= 0.000000000245  diff Force= 0.000000003879
  13  large3_example/N1C999.dat        Elapsed time(s)=   97.69  diff Utot= 0.000000000507  diff Force= 0.000000000014
  14  large3_example/Ni63-O64.dat      Elapsed time(s)=    9.10  diff Utot= 0.000000000113  diff Force= 0.000000000816
  15  large3_example/Pt500.dat         Elapsed time(s)=  112.46  diff Utot= 0.000000004271  diff Force= 0.000000482221
  16  large3_example/Pt63.dat          Elapsed time(s)=    7.42  diff Utot= 0.000000002260  diff Force= 0.000000017833
  17  large3_example/Si1280-LNO.dat    Elapsed time(s)=  213.54  diff Utot= 0.000000005864  diff Force= 0.000000000396
  18  large3_example/SialicAcid.dat    Elapsed time(s)=    4.55  diff Utot= 0.000000001706  diff Force= 0.000000000017
  19  large3_example/ZrB2_2x2.dat      Elapsed time(s)=   20.39  diff Utot= 0.000000001997  diff Force= 0.000000004843
  20  large3_example/nsV4Bz5.dat       Elapsed time(s)=    7.52  diff Utot= 0.000000001286  diff Force= 0.000000003773

Total elapsed time (s)      831.72
```



#Appendix 1: Online Location of Macro

[https://github.com/RhoInc/sas-BreakIt] (https://github.com/RhoInc/sas-BreakIt)

[https://github.com/RhoInc/sas-axismacro] (https://github.com/RhoInc/sas-axismacro)

___
#Appendix 2: Creating Data

##Creating Data with One Gap
```
data norm_trtdiff;
   do i=1 to 2;
      do j=1 to 100;
         do k=1 to 10;
         trtn=i;
         subject=j;
         time=k; 
         if trtn=1 then value=rand('NORMAL',10,1);
         else if trtn=2 then value=rand('NORMAL',100, 1);output;
         end;
      end;
   end;
   label trtn='Treatment Group' time='Time Point' value='Value of Interest';   
run;
```

##Creating Data with Two Gaps
```
data norm_trtdiff_2gap;
      do i=1 to 3;
         do j=1 to 100;
            do k=1 to 10;
               trtn=i;
               subject=j;
            time=k; 
            if trtn=1 then value=rand('NORMAL',10,1);
            else if trtn=2 then value=rand('NORMAL',100, 1);
            else if trtn=3 then value=rand('NORMAL',300, 1); output;
         end;
      end;
   end;
   label trtn='Treatment Group' time='Time Point' value='Value of Interest'; 
run;
```

##Creating Data with Three Gaps
```
data norm_trtdiff_3gap;
   do i=1 to 4;
      do j=1 to 100;
         do k=1 to 10;
         trtn=i;
         subject=j;
         time=k; 
         if trtn=1 then value=rand('NORMAL',10,1);
         else if trtn=2 then value=rand('NORMAL',100, 1);
         else if trtn=3 then value=rand('NORMAL',300, 1);
         else if trtn=4 then value=rand('NORMAL',600, 1);output;
         end;
      end;
   end;
   label trtn='Treatment Group' time='Time Point' value='Value of Interest'; 
run;
```

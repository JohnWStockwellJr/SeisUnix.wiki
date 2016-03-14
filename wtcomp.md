== WTCOMP - COMPression of WT compressed data    ==             
 
:: Usage:
                                                                       
::<source> wtcomp < stdin > sdtout </source>                                           
                                                                        
:: Required Parameters:   

:::: <source> n1=  </source>                  number of samples in the fast (first) dimension 
:::: <source> n2=  </source>                  number of samples in the slow (second) dimension
                                           
:: Optional Parameters:  

:::: <source> nstage1=  </source>           number of stages (set automatically based on n1)
:::: <source> nstage2=  </source>           number of stages (set automatically based on n2)
:::: <source> nfilter=11 </source>          number of filters                               
:::: <source>  error=0.01 </source>            acceptable error                    

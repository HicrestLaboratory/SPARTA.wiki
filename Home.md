Welcome to the SPARTA wiki!


# SPARTA architecture notes

## utility.c
### Input file
Read
* sorted edge list (SNAP style)
* mtx supported 
* VBR 

### CSR
* from the input file to CSR;
* our CSR stores the number of elements of i-row and not the position of the first element for the i-row; 
* shape = 0 e.g., no symmetric squared matrix  
* boolean matrix = 0  
Need to be revised... 

## reordering.c # 
It reads env configuration and use OpenMP to convert into VBR according to a specific algorithm. 
Access to routine for computing statistics from CSR. 
### data-structure (CSR struct, algo,  pointer to VBR) 
return in VBR 
* Variable block
* Fixed block 

## examples: a main for each architecture supported
(readfile - convert if any - multiply )  
* CUDA 
* GraphCore
* IBM 
* Intel
* Others 


## benchmark.c: similar to examples
* Synthetic matrices 
* Synthetic graphs 
* Read files as implemented in examples 




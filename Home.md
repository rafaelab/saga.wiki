Welcome to the SAGA wiki!

SAGA (**S**QLite **A**MR **G**rid **A**pplication) is a simple code to allow [CRPropa 3](https://github.com/CRPropa/CRPropa3) to read magnetohydrodynamical simulations of the cosmic web done using the [RAMSES](http://magnet.ens.fr/?ramses-mhd) code.

Reading a full MHD simulation with CRPropa is memory and time consuming, so here we use a simple script to convert the RAMSES output into a [SQLite 3](http://www.sqlite.org/) [R-Tree](http://www.sqlite.org/rtree.html). 
By doing this CRPropa will be able to query the database containing magnetic field strengths and baryon density much faster than with a C++ code. This approach relies on the efficient data structure of the R-tree, which indexes each cell according to its position, hence optimizing the performance of the queries.
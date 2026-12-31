# Project data

Some projects make the data they produce on COSMA available to other
researchers.  For data available on the web, see [data links](links.md).

## FLAMINGO

To work with data from the [FLAMINGO](https://flamingo.strw.leidenuniv.nl/)
simulations on COSMA:

1. Create a [SAFE](https://safe.epcc.ed.ac.uk/dirac/) account, if you do not
   have one (see [getting an account](account.md)).
2. Request a COSMA login account for project **do012**.

Once your account is set up, you can log in to COSMA and read the data from
the login nodes, and run analysis jobs through Slurm, using the cosma-analyse Slurm partition.

For interactive access you can use e.g.:

srun -p cosma-analyse -A do012 -t 10 --pty /bin/bash

Note that interactive access is not ideal as it will consume compute resource very inefficiently. You are better to submit a [batch script](slurm.md).

If you need the data without a COSMA account, an S3-compatible share can be
made available, which lets you mount the data locally on your own system.  Contact
cosma-support if this would be useful.  

For reading FLAMINGO data remotely,
see also the FLAMINGO HDF5 streaming service on the
[data links](links.md) page.

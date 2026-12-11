
# build apptainer

export APPTAINER_TMPDIR=/home/dooyoon/Containers/tmp
sudo -E apptainer build cuda12_gcc12.sif cuda12_gcc12.def

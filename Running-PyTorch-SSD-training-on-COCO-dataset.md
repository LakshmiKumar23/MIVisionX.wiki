To run the training example, pull an already existing docker and run it

```
sudo docker pull lakshmikumar/rocm3.7_pytorch_mivisionx:v0.3
sudo docker run -v /home/master/:/root/dockerx -it --network=host --device=/dev/kfd --device=/dev/dri --ipc=host --shm-size 126G --group-add video --cap-add=SYS_PTRACE --security-opt seccomp=unconfined lakshmikumar/rocm3.7_pytorch_mivisionx:v0.3
```

The docker contains all the pre-requisites. MIVisionX is built and installed.

* Step 1: Clone this [github repo](https://github.com/LakshmiKumar23/MLPerf-mGPU-dev/) and checkout the new_SSD_Train branch
```
git clone https://github.com/LakshmiKumar23/MLPerf-mGPU-dev/
git checkout new_SSD_Train
cd SSD/
```

* Step 2: Modify the run_script.sh script in the folder to give the appropriate path for the COCO single class or entire data set on line 7. And replace line 10 with this:
```
Line 10: python3.6 -m bind_launch --nproc_per_node 1 --nsockets_per_node 1 --ncores_per_socket 8 ./main.py ${CMD} 2>&1 | tee runcheck.log.${CURRENTDATE}
```

* Step 3: Export libraries
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/rocm/mivisionx/lib/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/rocm/rpp/lib/
```

* Step 4: Run the training script
```
./run_script.sh
```
### Terminal #1 API Server
We need to disable the dev default beam_path/camera because they will be unavailable (using the SLICOPS environment variables).
```bash
conda activate slicops
source /afs/slac/g/lcls/epics/setup/envSet_prodOnDev.bash
SLICOPS_SLICLET_SCREEN_DEV_BEAM_PATH= SLICOPS_SLICLET_SCREEN_DEV_CAMERA= slicops service ui_api --tcp-port=$SLICOPS_BASE_PORT
```

### Terminal #2 Vue Dev Server
```
cd ~/src/slaclab/slicops
bash etc/run.sh vue
```

You can now select the CU_HXR beam path and then the VCC camera.
<img width="800" height="510" alt="Untitled 2" src="https://github.com/user-attachments/assets/a9179b90-2ad0-4e5d-94c9-6cb0b7ad6880" />




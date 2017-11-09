Setup Environment for UMOG on Arch Linux
============================

Clone the Repository
------------------------
This will clone the repository into a folder that is loaded by Blender by default. This will be in the Testing category of Blender plugins. You could clone the repo in another file location and add/set it as the scripts path in Blender. All code is for a bash terminal; make sure to replace you with your username. The current algorithms for dealing with voxels and doing reaction diffusion require OpenGL 4.1.
```bash
sudo pacman -S cython python-numpy
cd /usr/share/blender/2.79/scripts/addons_contrib/
sudo chown -R you .
git clone https://github.com/hsab/UMOG.git
cd UMOG/umog_addon/packages/
chmod +x install.sh
./install.sh
cd ../..
python setup.py --noversioncheck --pyximport
```

After this the plugin should be able to be enabled from Blender without any errors.
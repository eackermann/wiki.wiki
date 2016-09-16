	conda install -c https://conda.anaconda.org/menpo opencv3
	sudo apt-get install libav-tools

	conda install conda-build
	conda upgrade conda
	conda upgrade conda-build

	conda skeleton pypi scikit-video
	conda build scikit-video

	conda install --use-local scikit-video


	pip install sk-video INSTEAD of scikit-video

	see https://github.com/ContinuumIO/anaconda-issues/issues/121

==============

https://github.com/ckemere/hmmlearn
conda install numpy scipy scikit-learn
cd into temp
git clone https://github.com/ckemere/hmmlearn.git
python setup.py install

conda install seaborn
conda install setuptools
conda install pyopengl

pip install tqdm
conda install -c pyzo imageio

tqdm
skimage
imageio
opencv


https://blogs.msdn.microsoft.com/pythonengineering/2016/04/11/unable-to-find-vcvarsall-bat/ --> installing this worked for hmmlearn

http://stackoverflow.com/questions/23691564/running-cython-in-windows-x64-fatal-error-c1083-cannot-open-include-file-ba

look at greenlet package and theano, dask


conda install conda-build
conda skeleton pypi tqdm
conda build tqdm
conda install --use-local tqdm

	pip install imageio
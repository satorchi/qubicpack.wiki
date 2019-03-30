# qubicpack

Qubic Pack
----------

authors:
- Steve Torchinsky <satorchi@apc.in2p3.fr>
- Michel Piat
- Jean-Christophe Hamilton
- and other members of the QUBIC team


QubicPack is implemented as a python class with a number of methods.
It is intended to be used with your favourite python environment, such
as ipython or Jupyter.  A simple example of a qubicpack program is the
following:

    >>> from qubicpack import qubicpack
    >>> go=qubicpack()
    >>> Vtes=go.get_iv_data()

The above three lines will run the I-V curve measurements for all TES.
Afterwards, you have all the data saved in the qubicpack object.  The
data has also been saved to a file for future analysis offline.

QubicPack can be used to read and plot saved data.  For example, to
plot the I-V curve of TES#70 from data saved on 4 August 2017, do the
following:

    >>> from qubicpack import qubicpack
    >>> go=qubicpack()
    >>> go.read_fits('QUBIC_TES_20170804T134238UTC.fits')
    >>> go.plot_iv(70)

More detailed help is available at https://github.com/satorchi/qubicpack/wiki

QubicPack is installed on the computer in the Millimetre Lab at APC.
The machine is called LaboMM.  As of this writing, the machine has IP
address: 134.158.187.56.  This machine is accessible remotely, and
QUBIC can be controlled by making an ssh connection to LaboMM and
running your QubicPack python scripts.  Any machine within the APC
network can run pystudio and QubicPack to communicate with the Local
Control Computer.  QubicPack can also be used offline to work with
data previously saved.

A QubicPack object (called "go" in the example above) has a number of
methods and internal variables which are required to run measurements.
Once you create a QubicPack object, the parameters will have their
default values.  Changing a parameter, such as the integration time,
for example, will make the change available to all the methods which
use integration time, so that you don't have to reset the parameter
for every type of measurement.

Detailed help
------------

Help documentation can be found on the wiki hosted by GitHub:
https://github.com/satorchi/qubicpack/wiki



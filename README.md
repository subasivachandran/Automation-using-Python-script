# Abaqus post-processing with Python

These scripts turn Abaqus output database histories into displacement plots and text files for comparing normal, shear and combined loading. They use the Abaqus Python interface to read the histories and NumPy to assemble the data.

## Choose a script

| Goal | Entry point | Output |
| --- | --- | --- |
| Plot all three displacement components | [U123 displacement.py](U123%20displacement.py) | One viewport with U1, U2 and U3 against time |
| Inspect one direction | [U1](U1displacement.py), [U2](U2%20displacement.py) or [U3](U3%20displacement.py) | A single displacement history |
| Export paired histories | [SDU1.py](SDU1.py), [SDU2.py](SDU2.py) or [SDU3.py](SDU3.py) | Pipe-delimited files with time, displacement and stress |

## Try a displacement plot

1. Download the repository and open a working copy in a compatible Abaqus/CAE environment with NumPy.
2. Set the working directory to the folder containing `displacement.odb`.
3. Choose **File → Run Script** and select `U123 displacement.py`. Inspect the three curves in the displacement plot.
4. To inspect the values outside Abaqus, run `SDU1.py` and open `SDU1.txt` with `|` as the separator. Use a fresh working directory to avoid overwriting an earlier export.

## How the histories line up

The scripts read six named load steps. They pair the displacement at node `FUEGETEIL-2.8` with stress at integration point 1 of element `KLEBSCHICHT-1.1`. The component pairs are U1/S13, U2/S23 and U3/S33.

Before using a different database, check the step order, region names and sampling intervals. The scripts offset step times by fixed increments and assume that the frame and history arrays line up.

## Other files

`EinElementModell.cae` and its journal contain a model example. The general tensile-test script illustrates stress and strain calculations from RF3 and U3. It includes console prompts and references a separate `Tensiletest.odb` that is absent here. Use the displacement scripts above for the included example.

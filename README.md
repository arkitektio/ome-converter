# ome-converter

<!-- arkitekt:badge -->
[![Open in Arkitekt](https://arkitekt.live/img/badge/open-in-arkitekt.svg)](https://arkitekt.live/deeplink?orkestrator=%2Fdo%2Fv1%2Frepo.install%3Fsource%3Doci%253Aghcr.io%252Farkitektio%252Fome-converter)
<!-- /arkitekt:badge -->

Converts any file Bio-Formats can read (czi, lif, nd2, ome-tiff, ...) into mikro datasets,
one pyramided `ArrayDataset` per series.

Everything the file says about a series is pinned to a coordinate. The OME document goes on
the series' origin. Each channel's histogram and name go on that channel. What the series was
recorded with and how is said once, of the dataset (see [Recordings](#recordings)). Every
calibrated series is registered into one micrometer space. Each series gets a scene of its own over that space, with **one layer
per channel**. The only exception is a packed 8-bit RGB(A) photograph, which gets one RGB
layer. A file with no pixel calibration is not placed in that space. It is staged in its
own pixel grid instead. The module docstring in `app.py` has the whole contract.

Tile scans are handled differently. Bio-Formats splits a LIF tile scan into one series per
tile, all with the same name. Every tile is still uploaded and registered. If the file also
has the stitched image (the same name plus `merged`, e.g. `R 1_Merged`), only the stitched
image gets a scene. If it does not, the tiles share one mosaic scene.

The app started as a copy of `testing/converter_ome_dataset.py`.

## Recordings

A dataset says once what it was recorded with and how, over all its axes:

- **`recordedWith`** is the light path of all channels as one (`light_path.py`): the light
  source, the filters and the dichroic, the objective, the sample on the stage, and back to
  the detector. A part is there when a channel refers to it. The microscope's model and
  serial number identify the whole.
- **`recording`** is what was done, as blocks in blocks (`ome_recording.py`): loops over the
  timepoints and planes, what was held meanwhile, and which detector read which channel for
  how long.
- **`startedAt`** is `AcquisitionDate` and the `DeltaT` of the first plane; the other planes'
  are the `starts` of their loops. A date without a zone is not said, and OME has no word for
  when an image was finished.

OME has no word for the order of a run either, only the times of planes:

| `DeltaT` of the planes | Blocks, from the outside in |
|---|---|
| one channel after the other, at every plane | timepoints and planes, channels in turn |
| one channel's stack after the other's | timepoints, channels in turn, planes |
| the same for all channels, or missing | timepoints and planes, channels in an UNKNOWN order |

- **Only what the file states is there.** Which of several light sources lit a channel that
  names none is not said. Neither is what a channel was read by when it names no detector.
- **A camera reads the picture at once, a PMT or a photodiode one pixel after the other.** The
  detector's type says which it was, else the channel's acquisition mode. Where neither does,
  the read says no more than which channel it gave. A stitched picture, or one larger than any
  sensor, is not said to be one read.
- **Parts that were changed between the channels** (the filters before the one camera all of
  them name) are the slots of a changer.
- **Claims** (`stated`) are what no part would show: the emission wavelength, an excitation
  without a laser of that line, the exposure time of a scanned picture. On a part, they are a
  light source's `Power`, which OME does not say the meaning of, and the calibrated
  magnification of an objective.
- **An attenuation** is what was taken away, so the intensity is the rest of it.
- **A position that is no length** (OME's default unit, "reference frame") is left to the
  record. So are the fluorophore, the contrast method and the correction of an objective.
- **An image of which nothing but its axes is known** has no recording: an OME-TIFF is also
  what segmentations and exports are kept in.

## The action

**Convert OME file to Datasets** (`convert_ome_file_to_datasets`) takes a mikro `File`,
plus `levels`, `method`, `stage_scene` and `world_name`. It returns the datasets it made.
If one series fails, it is logged and the others still convert. The action fails only when
every series does.

## Java

Bio-Formats runs on the image's system JRE. The jars are resolved when the image is built
(`BIOFORMATS_VERSION`, pinned in the flavour's Dockerfile) and kept under `/opt/jgo`, so a
pod never needs the network to read a file. To move to a newer Bio-Formats, raise the
pin there. A local run (`arkitekt run dev`) downloads its own JRE and jars the first time
it reads a file.

## Developing

```sh
uv run pytest             # offline: no server, no JVM
uv run arkitekt check
uv run arkitekt plugin build -p linux/amd64
```

# pixinsight-scripts

Various pixinsight scripts.

# Install

TODO once I have setup publishing...

# Documentation

## AddStars

Used in conjuction with StarXTerminator.  Assumes the extracted stars are the original image id appending with `_stars`.  Makes it easier to quickly add any stars back into the image they originated from.  Useful to do manipulation of nebula without stars to minimize impact on those stars.

## AddViews

Merges (adds) all open images whose view id matches a regular expression into one output image.  Used for building a rejection_low composite after image integration.  This aids in the initial crop of the monochrome frames.

Script parameters, both required:

* input_view_match: regular expression, searched anywhere in each open view id (not anchored, not a prefix match)
* output_view_name: id of the merged result.  If the active view is one of the matches it becomes the result, otherwise a new image is created.

Example, `input_view_match` = `^rejection_low[0-9]*$` and `output_view_name` = `rejection_low_all`.  If no open view matches, a warning is written to the console and nothing else happens.  The merged source images are closed.

## BetterEzDeconStarmask

Creates a better starmask for EZ Decon.  Uses StarXTerminator to build a starmask and adds it to the starmask created by StarNet.  The binarize process is tweaked from what EZ Decon uses.  Instead of a static threshold of 0.1 it uses the image mean as the reference.  For StarNet it is the actual mean.  For StarXTerminator it is image mean * 4 because it extracts much more faint bits of the star halos.

Can control if this uses StarNet and/or StarXTerminator from script parameters:

* use_starnet: default=false, set to "true" to use StarNet in the mask generation
* use_starxterminator: default=true, set to "false" to not use StarXTerminator in the mask generation

Note this script copies some functions from EZ Decon and EZ Common scripts.  Only `doBinarize` is modified.  For the original scripts, which you want to have to use this as intended, go to https://darkarchon.internet-box.ch:8443/

## CleanupFITSHeader

Removes all "HISTORY" headers from a FITS file.  Was necessary with older versions of MaskGen script as an example, where that script walked every FITS header looking for some specific things.  This was a big problem with a 19 hour integration of 1 minute subs.  With monochrome and using PixelMath the headers are no longer a problem as they don't survive the creation of color images.

## DustEnhancement

A script written to help bring out dust for Iris Nebula.  Not sure I like it anymore but it did it's job OK.

## FilterIdentifier

Renames the target view to the `FILTER` FITS header.

## CopyHeaders

Replaces the FITS keywords of the active image with those of another open image, except COMMENT, FILTER and HISTORY, which are not copied.  The keywords already on the active image are discarded.  The source is the first open image having a `RADESYS` keyword (plate solved), otherwise the first one having `DATE-OBS`.  If none is found a warning is written to the console.

## RemoveStars

Removes stars from the active image with StarNet v1, StarNet v2 and/or StarXTerminator (order from script parameters `position_0`..`position_2`) and creates the views `<id>_stars`, `<id>_orig` and `<id>_unscreened` as controlled by `keep_stars`, `keep_orig` and `keep_unscreened`.

## SetMask

Script to set mask and mask settings from script parameters.  

# Release

TODO, intent is to use simple python script `src/py/release.py` to create the updates.xri and release tarball.

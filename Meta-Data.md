# This page contains information on the meta-data specifications.

# Introduction

This document contains recommendations for representing meta-data about different kinds of recordings (for example, EEG, NIRS, fMRI, and so on). Please contribute only to those parts that you feel comfortable with, and please feel free to add comments to any other parts that you think need more consideration.

Meta-information is associated with a particular stream, and therefore it can be found in the !StreamHeader chunk of a stream. In particular, it is represented as an XML string within the `<desc>` tag.

# Call for contributions

The most important goal is to lay out and delineate the basic categories of the meta-information thoroughly. Details can be added later, but categories cannot be corrected after the first programs start supporting prematurely standardized content. The second most important topic is to specify details in those areas where you are a domain expert (and thus feel comfortable proposing names), to make sure that different programs can adhere to the same names and conventions when it comes to those details. 	

# Notes on editing

When editing please try to be consistent with the current naming/formatting style. The meta-information is presented within " \`\`\`xml " and " \`\`\` " tags. Comments are started by the # character. Use two spaces to indent by one level. Make sure to add a space before the end of the line.

Expert note: This is a human-readable description for a simplified XML grammar which does not include attributes. 

# Stream content types

Currently, specifications for meta-data associated with the following content-type values is available:
 - [EEG (for Electroencephalogram)](https://github.com/sccn/xdf/wiki/EEG-Meta-Data)
 - [MoCap Meta Data (for Motion Capture ] (https://github.com/sccn/xdf/wiki/MoCap-Meta-Data)
 - [Gaze Meta Data Gaze (for gaze / eye tracking parameters)] (https://github.com/sccn/xdf/wiki/Gaze-Meta-Data)
 - [Video Raw Meta Data VideoRaw (for uncompressed video)](https://github.com/sccn/xdf/wiki/Video-Raw-Meta-Data)
 - [Video Compressed Meta Data VideoCompressed (for compressed video)](https://github.com/sccn/xdf/wiki/Video-Compressed-Meta-Data)
 - [Audio Meta Data  Audio (for PCM-encoded audio)](https://github.com/sccn/xdf/wiki/Audio-Meta-Data)
 - [Markers Meta Data Markers (for event marker streams)](https://github.com/sccn/xdf/wiki/Audio-Meta-Data)

Further bits of meta-data that can be associated with a stream are the following:
 - [Human Subject Meta Data Human-Subject Information](https://github.com/sccn/xdf/wiki/Human-Subject-Meta-Data)
 - [Recording Environment Meta Data|Recording Environment Information](https://github.com/sccn/xdf/wiki/Recording-Environment-Meta-Data)
 - [Experiment Meta Data Experiment Information](https://github.com/sccn/xdf/wiki/Experiment-Meta-Data)
 - [Synchronization Synchronization Information](https://github.com/sccn/xdf/wiki/Synchronization)
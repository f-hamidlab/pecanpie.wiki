# class s2p
## Parameters
### Paths
| Parameter            | Data Type | Dimensions  | Description                                                   |
| :------------------- | :-------- | :---------- | :------------------------------------------------------------ |
| self.read_path       | str       | N/A         | path to directory with data files (.npy and .bin)             |
| self.save_path       | str       | N/A         | path to directory for saving. <br>(Default) same as read_path |
| self.save_path_fig   | str       | N/A         | path to directory for saving figure outputs                   |
| self.save_path_data  | str       | N/A         | path to directory for saving data outputs                     |

### Outputs from suite2p
| Parameter            | Data Type  | Dimensions        | Description                                               |
| :------------------- | :--------- | :---------------- | :-------------------------------------------------------- |
| self.F               | ndarray    | ROIs x timepoints | fluorescence traces (i.e. raw)                            |
| self.Fneu            | ndarray    | ROIs x timepoints | neuropil fluorescence traces (i.e. baseline)              |
| self.spks            | ndarray    | ROIs x timepoints | deconvolved traces (i.e. activities)                      |
| self.stat            | list       | ROIs x 1          | statistics computed for each cell                         |
| self.ops             | dictionary | N/A               | options and intermediate outputs                          |
| self.iscell          | ndarray    | ROIs x 2          | specifies whether an ROI is a cell, first column is 0/1, and second column is probability that the ROI is a cell based on the default classifier |
| self.bindata         | ndarray    | time x Ny x Nx    | registered (i.e. motion-corrected) images                 |

### Image data for plot/saving
- self.im            : list of dictionaries
    - ['data']     : ndarray, data to plot, (Ny x Nx) for image, (ROIs x timepoints) for line
    - ['title']    : str, figure title
    - ['xlabel']   : str, label of x-axis
    - ['ylabel']   : str, label of y-axis
    - ['xlim']     : array, [xmin, xmax]
    - ['ylim']     : array, [ymin, ymax]
    - ['cmap']     : str, colormap
    - ['canvas']   : int, number of the canvas to plot
    - ['type']     : str, type of plot, 'line', 'image', 'scatter'
    - ['plot']     : bool, whether to show plot or not
    - ['filename'] : str, filename of figure to save.

### Options and intermediate outputs
| Parameter           | Data Type | Dimensions        | Description                                                                        |
|:--------------------|:----------|:------------------|:-----------------------------------------------------------------------------------|
| self.selected_cells | ndarray   | N x 1             | indexes to selected cells <br>(Default) list of cells identified in suite2p        |
| self.dfof           | ndarray   | ROIs x timepoints | delta F over F                                                                     |
| self.df             | DataFrame | ROIs x properties | columns include 'iscell', 'area', 'radius', 'aspect_ratio', 'compact', 'solidity'  |

# class s2p
## Functions for external use
- self.__init__(read_path, save_path=None)
    - Initializes the class object s2p
    - INPUTS:
        - read_path : str <br>
            path to directory with data files (.npy and .bin)
        - save_path : str <br>
            path to directory for saving. If undefined, same as read_path.
    - OUTPUTS: <br>
        Parameters listed above
    - RETURNS: None

- self.im_plot(plottype, plot=True, filename=None)
    - Sets parameters for plotting according to plot type.
    - INPUTS:
        - plottype : str <br>
            - 'avg_bin'    = plots the registered binary data averaged over time
            - 'selected_cells' = plots the selected cells in peak delta F over F intensity
        - plot : bool
            Whether to show plot or not. (Default) True
        - filename : str <br>
            Filename of figure to save. If filename is not set, the figure will NOT be saved. (Default) None
    - OUTPUTS: If filename is specified, figure saved as .tif. Otherwise, none.
    - RETURNS: None

- self.plot_fig()
    - Visualizes image data and saving
    - INPUTS: None
    - OUTPUTS: If filename is specified, figure saved as .tif. Otherwise, none.
    - RETURNS: None

## Functions for internal use
- self.create_dataframe()
    - Create a DataFrame for storing metadata of cells. Insert existing data from self.stat and self.iscell.
    - INPUTS: None
    - OUTPUTS:
        - self.df: DataFrame
    - RETURNS: None
- self.read_npy(filename)
    - Loads data from .npy
    - INPUTS:
        - filename : str <br>
            filename of the .npy data file
    - OUTPUTS: None
    - RETURNS:
        - data <br>
            ndarray (ROIs x timepoints), data stored in the .npy data file

- self.cal_dfof()
    - Calculates delta F over F.
    - INPUTS: None
    - OUTPUTS: None
    - RETURNS:
        - data
            ndarray (ROIs x timepoints), delta F over F

# class Timer
## Functions
- self.__init__()
    - Initializes timer with current time
    - INPUTS: None
    - OUTPUTS: None
    - RETURNS: None

- self.tic()
    - Starts a new timer with current time
    - INPUTS: None
    - OUTPUTS: None
    - RETURNS: None
    
- self.toc()
    - Ends the timer and prints elapsed time. Restart timer.
    - INPUTS: None
    - OUTPUTS: None
    - RETURNS: None

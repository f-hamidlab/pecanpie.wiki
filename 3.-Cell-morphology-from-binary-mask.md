The original mask from output of suite2p looks like this: <br>
![Original binary mask](https://github.com/f-hamidlab/suite2ptools/assets/136696432/e1d49988-73c5-48d8-9155-1e32c3e64eca)

Note that some cells are broken or with disconnected parts. <br>

`binary_closing` from the package `skimage.morphology` is used to fill the gaps. Here is the image after binary closing: <br>
![binary closing](https://github.com/f-hamidlab/suite2ptools/assets/136696432/1deeb919-002e-4cb7-8cec-9c0363ef14f0)

`binary_opening` from the package `skimage.morphology` is used to remove the long and thin parts of the cells, presumably the axons or dendrites. Here is the image after binary opening: <br>
![binary closing and opening](https://github.com/f-hamidlab/suite2ptools/assets/136696432/c5c903f8-5152-467b-8210-1c83764c791b)

`measure.find_contours` from the package `skimage` is used to obtained the contours of the cells:<br>
![Contours of selected cells](https://github.com/f-hamidlab/suite2ptools/assets/136696432/934244f1-7071-41e2-b704-1fcf7bf3b2af)

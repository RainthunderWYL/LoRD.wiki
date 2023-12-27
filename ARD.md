## Theory

For detailed theoretical backgrounds of the ARD function, please refer to [this paper](https://arxiv.org/abs/2312.15589).

## Demo resources

Download all demo files: 

[OneDrive](https://1drv.ms/u/s!AsKfeg1K3uHvix273n6-TUCVV3SI?e=LUvb7a) / [Google Drive](https://drive.google.com/file/d/1zIH_6Cr8yErBFqvr2rQvQM4eeS2e1_Cm/view?usp=sharing) / [OneDrive for Nanjing University](https://njuedu-my.sharepoint.cn/:u:/g/personal/ky2211909_365_nju_edu_cn/EZMSEyZEkoRCsEUEkqjH77kBOhjeqBapAWiRvfkEpYN2Ww?e=6A7td3) / [Baidu Disk](https://pan.baidu.com/s/14NJ24LhBh6jwCGBFRkpEgQ) (Extraction code: otbq)

## The ARD function

```MATLAB
RDInfo = ARD(B1,B2,B3,x1,x2,x3,Parameters,N1,N2,N3);
```

* **B1**, **B2**, **B3**: 3D matrices of discrete magnetic field on three directions. Notice that they follow the **meshgrid** data model of Matlab, namely, the first dimension is $x^2$, the second dimension is $x^1$, and the third dimension is $x^3$.
* **x1**, **x2**, **x3**: 1D coordinate arrays on three directions. At present, ARD can only process **uniform Cartesian mesh**. But users can use interpolation to generate uniform Cartesian mesh inputs from other complex mesh models.
* **N1**, **N2**, **N3**: three **optional** inputs with the same size as the magnetic field data, which passes user-defined data of a nonideal electric field ($\bf N$) to ARD. Without N1-N3, ARD supposes the nonideal term is induced by a Joule dissipation with a constant resistivity and use $\mathbf{J}=\nabla\times\mathbf{B}$ to replace $\bf N$.
* **Parameters**: a structure containing fields of key configuration parameters as listed below.
    * If Parameters.ARD_AnalyzeAllGrids = 1, ARD analyzes all girds, which should be carefully considered because of the considerable costs of computational resources.
    * Parameters.ARD_ScalarThreshold defines a threshold of $\left|E_\parallel\right|$.
    * ARD can present a histogram of $\left|E_\parallel\right|$ without proceeding further analysis if Parameters.ARD_ShowThresScalarProfile is set as 1.
    * Because the magnetic Jacobian matrix $\mathbf{D}^{lmn}_B$ might have small trace components resulting from numerical errors, ARD provides an option to clean the trace by $\mathbf{D}^{lmn}_B-1/3tr\left(\mathbf{D}^{lmn}_B\right)\mathbf{I}$, which is controlled by Parameters.ARD_FixTrace.
    * If Parameters.NumRAMBlock is larger than 1, ARD divides the original field data into **NumRAMBlock** blocks and sequentially analyzes each block to avoid RAM overflow, which is useful for processing massive magnetic field data.

|Parameter Fields|Description|Values|
|----------|----------|----------|
|NumRAMBlock|Number of RAM blocks|Positive integer|
|OutputType |Select format of output file| -1: no output file; 0: .mat; 1: .csv|
|OutputDir |Output directory| String|
|OutputLabel |User-defined label on output filename |String|
|OutputExtraData| Output ExtraData| 0: false; 1: true|
|ARD_AnalyzeAllGrids| Skip Step 1 and analyze all grids| 0: false; 1: true|
|ARD_ScalarThreshold| Threshold value of $\left\vert E_\parallel\right\vert$ |Nonnegative real numbers|
|ARD_ShowThresScalarProfile |Draw a histogram of $\left\vert E_\parallel\right\vert$ without running ARD |0: false; 1: true|
|ARD_FixTrace |Fix the trace of $\mathbf{D}^{lmn}_B$ from numerical errors |0: false; 1: true|
|ARD_AnalyzeLocalEffects |Analyze local reconnection effects | 0: false; 1: true|

## The output: RDInfo structure

**RDInfo**: a structure containing two fields, i.e., **RDInfo.Data** and **RDInfo.ExtraData**.

**RDInfo.Data**: a $N_\mathrm{RD}\times 7$ matrix ($N_\mathrm{RD}$ is the number of grids recognized by ARD). Each row saves the data of an analyzed grid and the columns correspond to 7 key attributes, including **x1**, **x2**, **x3**, **RDType**, **Is2DExtrema**, **EigAngle**, and **RatioMTrace**.
* **x1**, **x2**, and **x3** are the $x^1$, $x^2$, and $x^3$ coordinates, respectively.
* **RDType** is an integer number taking values from 1 to 9, marking the types of $\mathbf{B}_\perp$.
* **Is2DExtrema** labels whether the grid is a 2D extreme point of $E_\parallel$ on the plane perpendicular to the magnetic field.
* **EigAngle** and **RatioMTrace** save the values of $\theta_\mathrm{eig}$ and $R_\mathrm{tr}$, respectively.

**RDInfo.ExtraData** is an optional output controlled by **Parameters.OutputExtraData**, which has 25 columns containing information of $\left|\mathbf{B}^{lmn}\right|$, $\mathbf{D}'^{lmn}_B$, $\hat{\bf e}_1^{lmn}$, $\hat{\bf e}_2^{lmn}$, $\hat{\bf e}_3^{lmn}$, and parameters for evaluating local reconnection effects.
* **Parameters.OutputExtraData** is forcibly set as 1 if **Parameters.ARD_AnalyzeLocalEffects** is enabled.
* ARD can also save the output RDInfo into .mat or .csv files, which is set by **Parameters.OutputType**.
* Users can customize the output directory by **Parameters.OutputDir** and also attach a label behind the filename via **Parameters.OutputLabel**.

## The input API

The **Tool_LoadData_Bin** function can load 3D magnetic field components from binary data.

The binary file should save the 3D data of $B^1$ in a 1D array, in which the $x^1$-direction index changes fastest and the $x^3$-direction index changes slowest.

See the demo for details.

## The demo script

You can quickly get familiar with the **ARD** function and several useful built-in tools by reading this demo script: 

```MATLAB
clear;
%% Set path of ARD
path('<Directory of LoRD>/LoRD/matlab',path); % !!! Use your own path of LoRD 

%% Load Data
DIM = [330,260,280]; % [n1,n2,n3]
Precision = 'double';
LIM = [-235,235,-185,185,0,400]; % [xmin,xmax,ymin,ymax,zmin,zmax]
[B1,x1,x2,x3] = Tool_LoadData_Bin('B1.bin',DIM,Precision,LIM);
[B2,~,~,~] = Tool_LoadData_Bin('B2.bin',DIM,Precision,LIM);
[B3,~,~,~] = Tool_LoadData_Bin('B3.bin',DIM,Precision,LIM);

%% Set Parameters
Parameters.NumRAMBlock = 4;    % Number of data blocks for saving RAM
Parameters.OutputType = 1; % -1: No output file; 0: mat-file; 1: csv-file
Parameters.OutputDir = '.';
Parameters.OutputLabel = 'Demo';
Parameters.OutputExtraData = 1;    % Output Extra Data

Parameters.ARD_AnalyzeAllGrids = 0;    % Analyze all grids
Parameters.ARD_ShowThresScalarProfile = 0;    % Depict histogram of DataThres without running ARD
Parameters.ARD_ScalarThreshold = 0.5;    % Threshold of DataThres
Parameters.ARD_FixTrace = 0;    % Fix trace of Jacobian when needed B2 M = M-1/3*trM*I
Parameters.ARD_AnalyzeLocalEffects = 0;

%% Run ARD
RDInfo = ARD(B1,B2,B3,x1,x2,x3,Parameters);

%%%%%%%%%%%%% You can stop here if just running ARD. %%%%%%%%%%%%%

%% Post analyze
% Tool_ARD_ReadRDInfo is a function for reading from RDInfo structure
x_RD = Tool_ARD_ReadRDInfo(RDInfo,'x1');
y_RD = Tool_ARD_ReadRDInfo(RDInfo,'x2');
z_RD = Tool_ARD_ReadRDInfo(RDInfo,'x3');
RDType = Tool_ARD_ReadRDInfo(RDInfo,'RDType');
Is2DExtrema = logical(Tool_ARD_ReadRDInfo(RDInfo,'Is2DExtrema'));
B0_RD = Tool_ARD_ReadRDInfo(RDInfo,'B0','Extra'); % Read from RDInfo.ExtraData
[X1,X2,X3] = meshgrid(x1,x2,x3);

%% Draw figure
figure1 = figure('Units','centimeters','Position',[1 1 15 8.5]);
axes1 = axes('Parent',figure1,'Position',[0.1,0.07,0.85,0.95]);
hold(axes1,'on');
box(axes1,'on');
grid(axes1,'on');
hal = xlabel('$x_1\,\left(\mathrm{Mm}\right)$','Interpreter','latex');
set(hal,'Position',[0,-250,0])
hal = ylabel('$x_2\,\left(\mathrm{Mm}\right)$','Interpreter','latex');
set(hal,'Position',[-270,0,0])
hal = zlabel('$x_3\,\left(\mathrm{Mm}\right)$','Interpreter','latex');
set(hal,'Position',[-240,180,100])

b_RD = RDType == 1 & Is2DExtrema; % X-type: 2D extremal Epara
plot3(x_RD(b_RD),y_RD(b_RD),z_RD(b_RD),'.','MarkerSize',2);
b_RD = RDType == 2 | RDType == 3 & Is2DExtrema; % O-type: 2D extremal Epara
plot3(x_RD(b_RD),y_RD(b_RD),z_RD(b_RD),'.','MarkerSize',1);

hs = slice(X1,X2,X3,B3,[],[],[0]); 
set(hs,'EdgeColor','none');
colormap('gray');

set(axes1,'XLim',[-200,200],'YLim',[-180,180],'ZLim',[0,200],...
    'DataAspectRatio',[1,1,1],...
    'TickDir','in','layer','top','TickLabelInterpreter','latex',...
    'FontSize',8,'Projection','perspective', 'BoxStyle','back');
view(axes1,[-35 12]);

%% Trace several field lines at the flux rope top
% Define initial positions (randomly sampled within a sphere):
R0_O = [-41.47 4.29 131.56]; % Position of sphere center
Radius_O = 20; % Radius of sphere
n_sample_O = 20; % Number of initial samplings
LineConf.Len = 10000;
LineConf.Color = 'k'; % Field-line color
LineConf.Style = '-'; % Field-line style
LineConf.Width = 0.5; % Field-line width

% The field-line preview function:
hflO = Tool_PreviewFieldLines(B1,B2,B3,x1,x2,x3,'s',...
                              R0_O,Radius_O,n_sample_O,LineConf);
hold off;

```

The demo script outputs this figure:

![demo](https://github.com/RainthunderWYL/LoRD/assets/30300990/f735f961-3ee3-4196-99ee-046c755acf76)


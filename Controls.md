# Desktop Menu - Page Layout

### Desktop Page

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/DesktopMenuAvecItems.gif"></img>

``` 
<Window 
  ...
  Classes="NakedWindow" 
  xmlns:suki="clr-namespace:SukiUI.Controls;assembly=SukiUI"
>

 <suki:DesktopPage
        Title="Suki UI Testing - New Project"
        LogoColor="#2f54eb"
        LogoKind="Xaml"
        MenuVisibility="True"
        IsMaximizeButtonEnabled="False"
        IsMinimizeButtonEnabled="False"
        Name="myPage">
        <suki:DesktopPage.MenuItems>
            <MenuItem Header="File">
                <MenuItem Header="File" />
                <MenuItem Header="Edit" />
                <MenuItem Header="Help" />
            </MenuItem>
            <MenuItem Header="Edit" />
            <MenuItem Header="Help" />
        </suki:DesktopPage.MenuItems>
    
    <Grid> Content </Grid>
    </suki:DesktopPage>
</Window>

``` 

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/DesktopMenuSansItems.gif"></img>

``` 
<Window 
  ...
  Classes="NakedWindow" 
  xmlns:suki="clr-namespace:SukiUI.Controls;assembly=SukiUI"
>

<suki:DesktopPage
        Title="Suki UI Testing - New Project"
        LogoColor="#2f54eb"
        LogoKind="Xaml"
        MenuVisibility="False"
        IsMaximizeButtonEnabled="False"
        IsMinimizeButtonEnabled="False"
        Name="myPage">

	<Grid> Content </Grid>
</suki:DesktopPage>
</Window>

``` 

- The DesktopPage Control can show a dialog inside the window, go to `Interactivity -> Dialog` to get more information.
- Minimize and maximize buttons can be enabled in XAML by setting `IsMinimizeButtonEnabled` and `IsMaximizeButtonEnabled` properties to `True`. Default is `False`.

### Side Menu

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/SideMenu3.gif"></img>

- Header content can overlap sidebar toggle button if its content is too wide. To prevent that, either design header content layout to be narrower, or set `SideMenuModel.HeaderContentOverlapsToggleSidebarButton` property to `False`. Default is `True`.  `HeaderContentOverlapsToggleSidebarButton` moves header content under the button.  

Xaml Code Method
</br>
<details>
  <summary>Click to see more</summary>
  
  ``` 
  <suki:DesktopPage
        LogoColor="#2f54eb"
        LogoKind="Xaml"
        MenuVisibility="False"
        Title="Suki UI Testing - New Project">
	
  <suki:SideMenu>
      <suki:SideMenu.DataContext>
        <suki:SideMenuModel>
          
          <suki:SideMenuModel.HeaderContent>
            <!-- Header Content -->
          </suki:SideMenuModel.HeaderContent>
          
          <suki:SideMenuModel.MenuItems>	  
            <suki:SideMenuItem Header="DashBoard" Icon="CircleOutline">
              <suki:SideMenuItem.Content>
                <!-- Dashboard Content -->
              </suki:SideMenuItem.Content>
            </suki:SideMenuItem>
	    
	    <!-- Other SideMenuItems ... -->
	    
          </suki:SideMenuModel.MenuItems>
	  
	  <suki:SideMenuModel.FooterMenuItems>
	  	<!-- SideMenuItems -->
	  </suki:SideMenuModel.FooterMenuItems>
          
        </suki:SideMenuModel>
      </suki:SideMenu.DataContext>
    </suki:SideMenu>
    
  </suki:DesktopPage>
  ```
</details>
  
Code-Behind method
  </br>
  
<details>
  <summary>Click to see more</summary>

- YourUsercontrol.axaml
``` 
<Grid Name="myGrid"></Grid>
``` 

- YourUserControl.axaml.cs
``` 
            InitializeComponent();

            this.FindControl<Grid>("myGrid").Children.Add(new SideMenu()
            {
                DataContext = new SideMenuModel()
                {
                    CurrentPage = new Grid() { Background = Brushes.WhiteSmoke },
                    
                    HeaderContent = new TextBlock(){Text = "Jean ValJean"},
                    
                    MenuItems = new List<SideMenuItem>()
                    {
                        new SideMenuItem()
                        {
                            Icon = Material.Icons.MaterialIconKind.CircleOutline,
                            Header = "Dashboard",
                            Content = new TextBlock(){Text = "Dashboard Page"}
                        },
                        
                        ...
                    }
                }
            }); 
``` 
  
</details>



</details>

# Button - Inputs

### ToggleSwitch

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/ToggleSwitch3.gif"></img>

```
 <ToggleSwitch OffContent="No" OnContent="Yes" />
```


### Buttons

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/Buttons3.gif"></img>
```
 <Button Classes="Primary">
     <TextBlock>Primary</TextBlock>
 </Button>
 
 <Button Classes="Accent">
     <TextBlock>Accent</TextBlock>
 </Button>

 <Button>
     <TextBlock>Neutral</TextBlock>
 </Button>

 <Button Classes="Outlined">
     <TextBlock>Outlined</TextBlock>
 </Button>
```
 
 ### Slider
 
 <img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/Slider3.gif"></img>
 ``` 
 <Slider IsSnapToTickEnabled="True" Maximum="100" Minimum="0" TickFrequency="1" Value="50"></Slider>
 ``` 


 ### TextBox
 
 <img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/TextBoxBottom.gif"></img>
 ``` 
 <TextBox Classes="Prefix" Margin="5" Text="avaloniaui.net" Watermark="https://" />
 <TextBox Classes="Suffix" Margin="5" Text="avaloniaui" Watermark="@gmail.com" />
 <TextBox Margin="5" Text="Elem" />
 <TextBox Classes="BottomBar" Margin="5" Text="BottomBar" />
 <TextBox Classes="FlatTextBox" Text="Elem" />
 ``` 


### ComboBox

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/ComboBox.gif"></img>

```
 <ComboBox PlaceholderText="Select an item">
    <ComboBoxItem>
       <TextBlock>Main Item 1</TextBlock>
    </ComboBoxItem>
    <ComboBoxItem>
        <TextBlock>Main Item 2</TextBlock>
    </ComboBoxItem>
</ComboBox>
```

 ### NumericUpDown
 
 <img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/NumericUpDown.png"></img>
 ``` 
 <NumericUpDown></NumericUpDown>
 ```
 
 ### RadioButton 
 
 <img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/RadioButton.png"></img>
 ```
 <StackPanel Orientation="Vertical">
           <RadioButton Margin="5">Item 1</RadioButton>
           <RadioButton Margin="5">Item 2</RadioButton>
           <RadioButton Margin="5">Item 3</RadioButton>
</StackPanel>
 ```

# Progress

### Stepper

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/Stepper.gif"></img>


``` 
xmlns:suki="clr-namespace:SukiUI.Controls;assembly=SukiUI"
...

<suki:Stepper Name="myStep" />
```

```
this.FindControl<Stepper>("myStep").Steps = new List<string>() { "one", "two", "thre", "four", "five" };
this.FindControl<Stepper>("myStep").Index = 2;
```


### CircleProgressBar

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/CircleProgressBar3.gif"></img>
``` 
xmlns:suki="clr-namespace:SukiUI.Controls;assembly=SukiUI"
...

<suki:CircleProgressBar Height="130" StrokeWidth="11" Value="20" Width="130">
             <TextBlock Classes="h3">20</TextBlock>
</suki:CircleProgressBar>
``` 



### Loading

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/Loading3.gif"></img> 

 ``` 
xmlns:suki="clr-namespace:SukiUI.Controls;assembly=SukiUI"
...

<suki:Loading></suki:Loading>
``` 
     
     
### ProgressBar

<img src="https://raw.githubusercontent.com/kikipoulet/SukiUI/main/Images/ProgressBar3.gif"></img>
```
<ProgressBar  Value="60" />
``` 


## Table View
### UITableViewDelegate vs UITableViewDataSource


- Datasource methods are used to generate tableView cells, accessory views, header, and footer **before** they are displayed. 
- Delegate methods provide information about these cells, header, and footer along with other user action handlers and actions like cell selection

Our custom table view should conform to both `UITableViewDelegate` and `UITableViewDataSource` protocol

![image](https://user-images.githubusercontent.com/112206446/203447346-cd9d692b-93c5-4a9e-ac03-09d5637f99a8.png)

### Generate Table View using UIKit

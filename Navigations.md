# How to works

The project uses the Next.js Framework to strengthen and streamline your development experience. Therefore, it makes use of the Next.js router from version 13, which uses the file and folder paths within the `src/pages` folder to auto-generate each available path within the project.

If in your file structure you have the following path `src/pages/payments/index.mdx`, that will result in the user being able to access the path `https://docs.placetopay.com/payments`

As you could see in the previous example, the `index.mdx` files result in the path accessible from the browser being the folder where this file is located, in the previous example `payments`

# Service navigation (_`NAMESPACE_SELECTOR`_)

Selector used to identify which placetopay service the user is currently browsing.

It is located in the sidebar (Desktop) or the floating sidebar (Responsive):

## How to edit

The file to modify this is located in the path `src/constants/navigations.js`, in it there is a constant called `NAMESPACES_SELECTOR`.

This constant is an object with the keys `es` and `en` to identify each service in its language respectively. Each value is an array of objects that personify the data for each option of the selector.

These objects have the following properties:

| key | description |
|-----|-------------|
| `title` | Name of the service or main text of the option in the selector. |
| `description` | Brief description of the service or help text that will be displayed in the selector option. |
| `href` | Address to which the user will be sent once the option is selected. |
| `icon` | Representative icon that will be used to display in the selector option. (**JSX Component**) |

### Example
![image](https://github.com/user-attachments/assets/41b36976-977b-4235-863b-ff3f54a6745f)


### UI result example

#### Desktop:

![image](https://github.com/user-attachments/assets/199699a2-c338-45fc-b3d1-91d1bb819fa1)

#### Responsive:

![image](https://github.com/user-attachments/assets/e2c94e8d-a285-442f-9423-9d8fd8942d04)



# Tab navigation (_`TAB_NAVIGATION`_)

Each PlaceToPay service documentation has tabs, commonly used to divide theoretical documentation (such as step-by-step guides) from the service API documentation. These tabs are located at the top left of the Tab Header (Desktop) or below the Service selector (Responsive).

## How to edit

The file to modify this is located in the path `src/constants/navigations.js`, in it there is a constant called `TAB_NAVIGATION`.

This constant is an object with the keys `es` and `en` to identify each Tab in its language respectively. Each value is an object that personify the data for each option of the tab.

These objects have the following properties

| key | description |
|-----|-------------|
| `title` | Text of the option in the tab |
| `identifier` | Text to identify the first path slot in the browser path |
| `href` | Address to which the user will be sent when selecting the tab |
| `icon` | Representative icon that will be used to display in the responsive option. (**JSX Component**) |
| `links` | Array of objects representing the groups of links to be displayed in the navigation sidebar. |

### Example
![image](https://github.com/user-attachments/assets/14bc6c8b-df76-41c7-b444-2e4c2e21ba69)

### UI result example
#### Desktop
![image](https://github.com/user-attachments/assets/6ef12d7d-4baf-4814-98fd-7ca08308b1cd)

#### Responsive
![image](https://github.com/user-attachments/assets/001adebe-9871-4ee2-a30a-d64e0a8e034e)



# Sidebar Navigation

## How to edit

The file to modify this is located in the path `src/constants/navigations.js`, in it there is a constant called `TAB_NAVIGATION`.

This constant is an object with the keys `es` and `en` to identify each Tab in its language respectively. Each value is an object that personify the data for each option of the list of group navigations.

This has 3 important elements.

### Section group

| key | description |
|-----|-------------|
| `title` | Text that will appear in the sidebar navigation as the title of the link group. |
| `links` | Array of objects representing the groups of links to be displayed in the current section. |

#### Example
![image](https://github.com/user-attachments/assets/47b77606-e274-4c40-ad48-4457d35daff5)


### Link element or Parent sub-nav element

| key | description |
|-----|-------------|
| `title` | Text that will appear in the sidebar navigation as the title of the link or button (Element has sub-nav). |
| `href` | The path that the browser will direct to when the user selects the element in the sidebar (Optional, when element has sub-nav) |
| `links` | Array of objects representing the groups of links to be displayed in the current section. (Only required when you want to add a sub navigation to the element) |

#### Example
![image](https://github.com/user-attachments/assets/2c08538e-dacf-405f-8cbe-e16f28f3e995)


### Sub-Nav Link element

| key | description |
|-----|-------------|
| `title` | Text that will appear in the sub navigation as the title of the link. |
| `href` | The path that the browser will direct to when the user selects the element in the sub navigation. |

#### Example
![image](https://github.com/user-attachments/assets/c73205f0-2c22-4a65-a53a-7768cf21521c)

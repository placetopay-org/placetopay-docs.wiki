# Tab Component

If you want to add multiple `Tabs` to your page, this is the component you will need.

The component is available on all `MDX` formatted pages, so you do not need to import the component to use it.

The component is available via the `Tabs` object and any children or "tabs" you need will be represented by the `Item` property of the `Tabs` object.

To use this component you must cover all `Tabs.Item`s with a parent `Tabs` component.

Ex:

```mdx
<Tabs>
  <Tabs.Item title="Tab 1">
    Contenido del Tab 1
  </Tabs.Item>

  <Tabs.Item title="Tab 2">
    Contenido del Tab 2
  </Tabs.Item>
</Tabs>
```

As you can see in the example above, the `Tabs.Item` component receives a required `title` property which is used to indicate the text that will be displayed on the tab bar button.

## API

### Tabs

| name | default | description |
|------|---------|-------------|
| `children` | `undefined` | Child elements of the Tabs component |

### Tabs.Item

| name | default | description |
|------|---------|-------------|
| `children` | `undefined` | Content to be displayed when the tab is active |
| `title` | `undefined` | Tab button text in the tab bar |
| `slug` | `undefined` | Anchor used for the href attribute of the resulting `a` tag as a tab button |

## Interface example

![image](https://github.com/user-attachments/assets/06fe7291-1570-44ab-bf6a-7469fffb3e9f)

# Storybook
https://storybook.js.org/

## Why use Storybook?
Storybook allows developers to create UI components in isolation of the rest of the app. This allows them to iterate faster, encourages the creation of reusable components, and reduces the chances that features are delivered that don't meet requirements. Of course Storybook provides [their own arguments in favor](https://storybook.js.org/docs/react/get-started/why-storybook).

## How to use Storybook
### Creating Stories
Each story captures a component in a given state. You might have a story for your component as it looks on desktop, and another as it looks on mobile.

All the stories for a given component `<component>.js` will be in a file `<component>.stories.js` in the same folder. To create your first story, follow the docs [here](https://storybook.js.org/docs/react/writing-stories/introduction). Usually to get a story to work, you'll have to mock the props and any APIs being used by the component; look at [`Tree.stories.js`](https://github.com/waterthetrees/wtt_front/blob/main/client/src/pages/Tree/Tree.stories.js) as an example of how to do this.

Creating stories is completely optional; you can create a new component without making corresponding stories. However, it is recommended to make stories for your benefit to speed up your development process.

### Running Storybook
To run Storybook in your local environment and see your stories do:
```bash
npm run storybook
```

### Jest Integration
You may find that your story and the jest unit test are sharing the same data and mocks. In that case, you can use `composeStories()` to pull the story into your Jest test (see the "Usage" section [here](https://storybook.js.org/addons/@storybook/testing-react) for more info).
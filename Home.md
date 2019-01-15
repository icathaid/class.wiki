Reading 32 - Dynamic Forms

controlled components vs refs

The more traditional way to handle forms and state with react is to maintain state with the main 'controller' component, and let the inputs be 'dumb' components that handle the input data and push it back to the contoller when their callback function is triggered, but don't maintain their own state.  

It is also possible to make components store their own state and directly reference the DOM using refs, but it is not recommended, although it doesn't really explain why.

Using controller/dumb components, state is passed along to the dumb components in the form of props so that it can be accessed by the dumb component, but it must return manipulated data for the controller component to update state; the dumb component cannot affect state itself.

Form Types:

<Input />
	1D text input field
<Select />
	dropdown list of options
<Checkbox />
	boolean checkbox - requires additional event handling to push arrays to state if used in a group
<TextArea />
	2D text input field
<Button />
	button






Reading 11 & 12 - ORM

One of the primary differences between SQL and NoSQL databases is within the schema, or the shape of the data it stores.  SQL databases store their data in pre-defined tables, whereas NoSQL stores data in a document-style schema which can be dynamically modified.

SQL databases have a stronger, more structured, and more clearly defined language for interacting with the databases.  As such, they tend to perform better in systems that utilize complex queries.  

Because NoSQL has a dynamic schema that follows a key:value pair model, it is a better fit for storing data with a hierarchal structure.


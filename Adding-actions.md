The Automaton Builder GUI allows the user to undo and redo actions they've taken in building their automaton. For example, if they accidentally delete a state node and all of its transitions along with it, they can restore them by pressing "undo". This is standard behavior in most user applications these days, but it requires a bit more work and planning to implement. 

I'd suggest looking through the `StateManager` class and the various React UI functions to see how they work together to make undo/redo work and update correctly. 

On this page, I'll explain how to _not_ perform changes to the automaton from code, and then how it _should_ be done. 
For these purposes, let's imagine you are adding a new "favorite" status to individual nodes. This is exposed as the member `isFavorite: boolean` in the `NodeWrapper` class. You'd like the user to be able to toggle a node's "favorite" status via a checkbox in the UI. How would you go about implementing this?

## A naive approach to user actions
Your first instinct (mine, certainly) may be to hook up the `onChange` handler of the checkbox to set the value of `NodeWrapper.isFavorite`, like so:
```tsx
// BAD EXAMPLE - don't do this!
export default function NodeFavoriteEditor(props: NodeFavoriteEditorProps) {
	const node = props.node;
	const [isFavorite, setIsFavorite] = useState(node.isFavorite);
	useEffect(() => {
		node.isFavorite = isFavorite;
	}, [isFavorite]);
	return (
		<input
			type="checkbox"
			id="is-favorite"
			name="is-accept-state"
			checked={isFavorite}
			onChange={e => setIsFavorite(e.target.checked)}
		>
		</input>);
}
```
While this may seem like a nice, direct solution, **the system won't remember it as an action that can be undone or redone**. This means if the user clicks this checkbox and then presses the undo button, nothing will happen – or worse, an action from before this *will* be undone, and now the state of the automaton is corrupted (the user never had their automaton in this state before).

## The correct approach - using `UndoRedoManager` and `Action` objects
### Performing the action
As the program is built currently, all actions are routed through functions in `StateManager`. If you want to allow the user to perform a new action, you'll want to create a corresponding function in `StateManager`.

That being said, here's what a function for this "favorite" status might look like:
```ts
export default class StateManager {

	// Somewhere within StateManager
	public static setNodeIsFavorite(node: NodeWrapper, newValue: boolean) {
		// 1.
		let oldValue = node.isFavorite;

		// 2.
		let forward = (data: SetNodeIsFavoriteActionData) => {
			data.node.isFavorite = data.newValue;
		};

		// 3.
		let backward = (data: SetNodeIsFavoriteActionData) => {
			data.node.isFavorite = data.oldValue;
		};

		// 4.
		let action = new Action(
			"setNodeIsFavorite",
			`Mark "${node.labelText} as ${value ? 'Favorite': 'Not Favorite'}`,
			forward,
			backward,
			{ 'node': node, 'oldValue': oldValue, 'newValue': newValue }
		);

		// 5.
		UndoRedoManager.pushAction(action);
	}
}

// At the bottom of StateManager.ts
class SetNodeIsFavoriteActionData extends ActionData {
	public node: NodeWrapper;
	public oldValue: boolean;
	public newValue: boolean;
}
```

Let's go though what each of these parts of the function do:
1. We store the previous value of the property in a temporary variable, so that we know what it was before the action was performed.
2. We create the `forward` function. This runs as soon as the action is performed (when the user checks the "Favorite" checkbox in the UI, for example) as well as whenever they press the redo button and this is the next item on the action stack.
3. We create the `backward` function. This is run when the user presses the undo button. After this is run, the automaton should be identical to whatever it was before the user did the action in the first place.
4. We construct an `Action` object that encapsulates the functions, as well as data needed for them to function. Its constructor has several arguments:
	- `name` – An internal identifier for the type of action.
	- `displayString` – A human-readable string describing what the action did.
	- `forward` – The function to run whenever the action is performed or "redone" via the redo command.
	- `backward` – The function to run whenever the action is undone via the undo command
	- `data` – An object that is a subclass of `ActionData`. These are currently defined at the bottom of `StateManager.ts` with the relevant fields. The subclass name is used as the argument types for the `forward` and `backward` functions.
5. Finally, the action is passed to the `UndoRedoManager`. It will run the `forward` function, performing the action.
	- In some very few cases, you may not want the `forward` function to be run at first. If possible, you should try to avoid this. But if you can't get around it, you can pass `false` as a second optional argument (titled `performForward`), and then `forward` will only be run when the user redoes the action.

Once a function like this is set up, to change the "favorite" status of a given node, you'll just need to call this function with the node and new status:
```ts
StateManager.setNodeIsFavorite(theNode, true);
```

### Updating the UI to reflect the current state
We have a custom React hook, `useActionStack()`, which returns the current action stack contents and the current stack location. Unless you're specifically trying to visualize the contents of the stack, you'll probably only need to monitor the stack location, since a change in that value means the automaton has changed.

The approach I've gone with for updating the UI looks like this:
```tsx
export default function NodeFavoriteEditor(props: NodeFavoriteEditorProps) {
	const node = props.node;

	// 1.
	const [isFavoriteInternal, setIsFavoriteInternal] = useState(node.isFavorite);

	// 2.
	let updateIsFavorite = (isFavorite: boolean) => {
		setIsFavoriteInternal(isFavorite);
		StateManager.setIsFavorite(node, isFavorite);
	};

	// 3.
	const [_, currentStackLocation] = useActionStack();
	useEffect(() => {
		setIsFavoriteInternal(node.isFavorite);
	}, [currentStackLocation]);

	// 4.
	return (
		<input
			type="checkbox"
			id="is-favorite"
			name="is-accept-state"
			checked={isFavorite}
			onChange={e => updateIsFavorite(e.target.checked)}
		></input>
	);
}
```

The steps here are:
1. We create a state variable for this React component that stores internally whether or not its node is marked as "favorite". **Note that this variable, on its own, is _not_ tied to the node's actual "favorite" status (yet)!**
2. We create an "update" function, which will run whenever the user uses this UI to change the node's "favorite" status. It updates the internal state variable we created in step 1 to match, and then actually performs the action, pushing it to the action stack through `StateManager`.
	- The call to `setIsFavoriteInternal` here may not be necessary, since it is also called in the effect callback in step 4.
3. Whenever `currentStackLocation` changes, we get the new current "favorite" status of the node, and update the UI to match it.
4. We return the checkbox itself so it can be displayed to the user. **Importantly, the `onChange` callback uses `updateIsFavorite`. Do not use `setisFavoriteInternal` or `StateManager.setIsFavorite` here.**

With these two pieces in place, you should have a working UI that allows you to modify the "favorite" status of a node, and undo or redo those changes to your heart's content!
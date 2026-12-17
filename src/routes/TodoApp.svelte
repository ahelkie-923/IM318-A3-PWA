<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);      
    let storedList;
    let dueDate = $state('');
    let priority = $state('Normal');
    let filter = $state('All');
    let editing = $state(null);
    let editText = $state('');
    let removed = $state([]);
    let today = $state('');
    const rank = { High: 0, Normal: 1, Low: 2 };

    // Check and load from localStorage when the app first loads
    onMount(() => {
        today = new Date().toLocaleDateString('en-CA'); // local YYYY-MM-DD
        storedList = localStorage.getItem('storedList');
        if (storedList) {
            todoList = JSON.parse(storedList);
        }
    })

    // Update localStorage any time a change is made to the list
    function updateStorage() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    // Add items
    function addItem(event) {
        // prevent form submission from destroying page
        event.preventDefault();

        // 'adding' the todoItem to todoList
        todoList = [...todoList, {
            text: todoItem,
            done: false,
            due: dueDate,
            priority: priority
        }];
        dueDate = '';
        priority = 'Normal';

        // clear todoItem
        todoItem = '';
        updateStorage();
    }

    // Derived 'Done' list
    let doneList = $derived(todoList.filter(item => item.done));

    // Derived count of items still to do (used for the empty states)
    let pendingCount = $derived(todoList.length - doneList.length);

    //$inspect(todoList);

    // Pending items: highest priority first, then earliest due date
    let pendingList = $derived(
        todoList.filter(item => !item.done).toSorted((a, b) =>
            rank[a.priority ?? 'Normal'] - rank[b.priority ?? 'Normal'] ||
            (a.due || '9999').localeCompare(b.due || '9999'))
    );

    // Remember deleted items and their positions so they can be restored
    function remember(shouldRemove) {
        removed = todoList
            .map((item, index) => ({ item, index }))
            .filter(entry => shouldRemove(entry.item));
        todoList = todoList.filter(item => !shouldRemove(item));
        editing = null;
        updateStorage();
    }

    // Remove individual items
    function removeItem(target) {
        remember(item => item === target);
    }

    // Remove all done items
    function removeDone() {
        remember(item => item.done);
    }

    function undo() {
        for (const { item, index } of removed) todoList.splice(index, 0, item);
        removed = [];
        updateStorage();
    }

    function startEdit(item) {
        editing = item;
        editText = item.text;
    }

    function saveEdit(event) {
        event.preventDefault();
        if (editText.trim()) editing.text = editText.trim();
        editing = null;
        updateStorage();
    }

</script>


<form class="add-form" onsubmit={addItem}>
    <label class="visually-hidden" for="todo-item">New task</label>
    <input type="text" name="todo-item" id="todo-item" placeholder="What needs doing?" required autocomplete="off" bind:value={todoItem} >
    <button type="submit" class="add-button">Add item</button>
    <div class="extra-fields">
        <label>Due date <input type="date" bind:value={dueDate}></label>
        <label>Priority
            <select bind:value={priority}>
                <option>High</option>
                <option>Normal</option>
                <option>Low</option>
            </select>
        </label>
    </div>
</form>

<div class="filters">
    {#each ['All', 'Active', 'Completed'] as name}
        <button type="button" class="filter-button" aria-pressed={filter === name} onclick={() => (filter = name)}>{name}</button>
    {/each}
    <span>{pendingCount} {pendingCount === 1 ? 'item' : 'items'} left</span>
</div>

{#if filter !== 'Completed'}

<div class="todo-list">
    {#if todoList.length === 0}
        <p class="empty">Nothing here yet. Add your first item above.</p>
    {:else if pendingCount === 0}
        <p class="empty">Everything is done.</p>
    {:else}
        <ul>
            {#each pendingList as item}
                <li>
                    {#if editing === item}
                        <form class="edit-form" onsubmit={saveEdit}>
                            <input type="text" aria-label="Edit task" required bind:value={editText}>
                            <button type="submit" class="text-button">Save</button>
                            <button type="button" class="text-button" onclick={() => (editing = null)}>Cancel</button>
                        </form>
                    {:else}
                        <label class="item-label">
                            <input type="checkbox" bind:checked={item.done} onchange={updateStorage}>
                            <span class:done={item.done}>
                                {item.text}
                                <small class:overdue={item.due && item.due < today}>
                                    {item.priority ?? 'Normal'} priority{item.due ? `, due ${item.due}` : ''}{item.due && item.due < today ? ' (overdue)' : ''}
                                </small>
                            </span>
                        </label>
                        <button type="button" class="text-button" aria-label="Edit {item.text}" onclick={() => startEdit(item)}>Edit</button>
                        <button type="button" class="remove-button" aria-label="Remove {item.text}" onclick={() => removeItem(item)}>&times;</button>
                    {/if}
                </li>
            {/each}
        </ul>
    {/if}
</div>
{/if}

{#if filter !== 'Active' && doneList.length > 0}
    <div class="done-list">
        <h2>Done items</h2>
        <ul>
            {#each doneList as item, index}
                <li>{item.text}</li>
            {/each}
        </ul>
        <button type="button" class="clear-button" onclick={removeDone}>Remove done items</button>
    </div>
{:else if filter === 'Completed'}
    <p class="empty">No completed items yet.</p>
{/if}

{#if removed.length > 0}
    <p class="undo" role="status">
        {removed.length === 1 ? 'Item' : `${removed.length} items`} removed.
        <button type="button" class="text-button" onclick={undo}>Undo</button>
    </p>
{/if}



<style>
    ul {
        list-style: none;
        margin: 0;
        padding: 0;
    }

    /* ---------- Add form ---------- */
    .add-form {
        display: flex;
        gap: 8px;
        margin-bottom: 20px;
    }

    .add-form input[type="text"] {
        flex: 1;
        min-width: 0;
        font: inherit;
        padding: 12px 14px;
        border: 1.5px solid var(--lineColour);
        border-radius: 12px;
        background: #f7f9fa;
        color: var(--textColour);
        transition: border-color 0.15s, background-color 0.15s, box-shadow 0.15s;
    }

    .add-form input[type="text"]::placeholder {
        color: var(--symbolColour);
    }

    .add-form input[type="text"]:focus {
        outline: none;
        border-color: var(--appAccentColour);
        background: #ffffff;
        box-shadow: 0 0 0 3px var(--appAccentColour-outline);
    }

    .add-button {
        font: inherit;
        font-weight: 600;
        padding: 12px 18px;
        border: none;
        border-radius: 12px;
        background: var(--appAccentColour);
        color: #ffffff;
        cursor: pointer;
        white-space: nowrap;
        transition: background-color 0.15s, transform 0.1s;
    }

    .add-button:hover {
        background: var(--appAccentColour-highlight);
    }

    .add-button:active {
        transform: translateY(1px);
    }

    .add-button:focus-visible,
    .clear-button:focus-visible,
    .remove-button:focus-visible {
        outline: 3px solid var(--appAccentColour);
        outline-offset: 2px;
    }

    /* ---------- To-do list ---------- */
    .todo-list li {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        padding: 4px 4px 4px 0;
        border-bottom: 1px solid var(--lineColour);
        text-align: left;
    }

    .todo-list li:last-child {
        border-bottom: none;
    }

    .item-label {
        display: flex;
        align-items: center;
        gap: 12px;
        flex: 1;
        min-width: 0;
        padding: 10px 0;
        cursor: pointer;
        overflow-wrap: anywhere;
        line-height: 1.35;
    }

    /* Custom checkbox */
    .item-label input[type="checkbox"] {
        appearance: none;
        flex: none;
        width: 22px;
        height: 22px;
        margin: 0;
        border: 2px solid #b4c1c6;
        border-radius: 7px;
        background: #ffffff;
        display: grid;
        place-content: center;
        cursor: pointer;
        transition: background-color 0.15s, border-color 0.15s;
    }

    .item-label input[type="checkbox"]::after {
        content: "";
        width: 6px;
        height: 11px;
        border: solid #ffffff;
        border-width: 0 2.5px 2.5px 0;
        transform: rotate(45deg) scale(0);
        margin-top: -2px;
        transition: transform 0.12s ease-out;
    }

    .item-label input[type="checkbox"]:hover {
        border-color: var(--appAccentColour);
    }

    .item-label input[type="checkbox"]:checked {
        background: var(--appAccentColour);
        border-color: var(--appAccentColour);
    }

    .item-label input[type="checkbox"]:checked::after {
        transform: rotate(45deg) scale(1);
    }

    .item-label input[type="checkbox"]:focus-visible {
        outline: 3px solid var(--appAccentColour);
        outline-offset: 2px;
    }

    .remove-button {
        flex: none;
        width: 32px;
        height: 32px;
        border: none;
        border-radius: 50%;
        background: transparent;
        color: var(--symbolColour);
        font-size: 1.4rem;
        line-height: 1;
        cursor: pointer;
        transition: background-color 0.15s, color 0.15s;
    }

    .remove-button:hover {
        background: var(--redColour-highlight);
        color: var(--redColour);
    }

    .done {
        color: var(--symbolColour);
        text-decoration: line-through;
    }

    .empty {
        margin: 8px 0 4px;
        padding: 20px;
        border: 1.5px dashed #c5d0d4;
        border-radius: 12px;
        color: var(--symbolColour);
        text-align: center;
    }

    /* ---------- Done list ---------- */
    .done-list {
        margin-top: 24px;
        padding-top: 20px;
        border-top: 1.5px solid var(--lineColour);
        text-align: left;
    }

    .done-list h2 {
        margin: 0 0 8px;
        font-size: 1rem;
        font-weight: 600;
        color: var(--symbolColour);
    }

    .done-list li {
        padding: 6px 0;
        color: var(--symbolColour);
        text-decoration: line-through;
        overflow-wrap: anywhere;
    }

    .clear-button {
        margin-top: 12px;
        font: inherit;
        font-weight: 600;
        padding: 9px 16px;
        border: 1.5px solid var(--lineColour);
        border-radius: 10px;
        background: transparent;
        color: var(--redColour);
        cursor: pointer;
        transition: background-color 0.15s, border-color 0.15s;
    }

    .clear-button:hover {
        background: var(--redColour-highlight);
        border-color: var(--redColour);
    }

    /* ---------- New features ---------- */
    .add-form { flex-wrap: wrap; }

    .extra-fields, .filters, .edit-form {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        gap: 8px;
    }

    .extra-fields { width: 100%; font-size: 0.9rem; color: var(--symbolColour); }

    .extra-fields input, .extra-fields select, .edit-form input {
        font: inherit;
        padding: 6px 10px;
        border: 1.5px solid var(--lineColour);
        border-radius: 10px;
        background: #f7f9fa;
        color: var(--textColour);
    }

    .edit-form { flex: 1; padding: 6px 0; }
    .edit-form input { flex: 1; min-width: 0; }

    .filters { margin-bottom: 12px; }
    .filters span { margin-left: auto; font-size: 0.9rem; color: var(--symbolColour); }

    .filter-button, .text-button {
        font: inherit;
        font-size: 0.9rem;
        font-weight: 600;
        padding: 6px 12px;
        border: 1.5px solid var(--lineColour);
        border-radius: 10px;
        background: transparent;
        color: var(--appAccentColour-highlight);
        cursor: pointer;
    }

    .filter-button:hover, .text-button:hover { background: var(--appAccentColour-outline); }

    .filter-button[aria-pressed="true"] {
        background: var(--appAccentColour);
        border-color: var(--appAccentColour);
        color: #ffffff;
    }

    .filter-button:focus-visible, .text-button:focus-visible,
    .extra-fields :focus-visible, .edit-form input:focus-visible {
        outline: 3px solid var(--appAccentColour);
        outline-offset: 2px;
    }

    small { display: block; color: var(--symbolColour); }
    .overdue { color: var(--redColour); }
    .undo { margin: 16px 0 0; color: var(--symbolColour); }

    /* Visually hidden, still read by screen readers */
    .visually-hidden {
        position: absolute;
        width: 1px;
        height: 1px;
        margin: -1px;
        padding: 0;
        overflow: hidden;
        clip: rect(0, 0, 0, 0);
        white-space: nowrap;
        border: 0;
    }
</style>

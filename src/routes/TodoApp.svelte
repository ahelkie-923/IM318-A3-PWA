<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);      
    let storedList;

    // Check and load from localStorage when the app first loads
    onMount(() => {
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
            done: false
        }];

        // clear todoItem
        todoItem = '';
        updateStorage();
    }

    // Derived 'Done' list
    let doneList = $derived(todoList.filter(item => item.done));

    // Derived count of items still to do (used for the empty states)
    let pendingCount = $derived(todoList.length - doneList.length);

    //$inspect(todoList);

    // Remove individual items
    function removeItem(index) {
        // remove the identified item from the todoList
        todoList.splice(index,1);
        updateStorage();
    }

    // Remove all done items
    function removeDone() {
        todoList = todoList.filter(item => !item.done);
        updateStorage();
    }

</script>


<form class="add-form" onsubmit={addItem}>
    <label class="visually-hidden" for="todo-item">New task</label>
    <input type="text" name="todo-item" id="todo-item" placeholder="What needs doing?" required autocomplete="off" bind:value={todoItem} >
    <button type="submit" class="add-button">Add item</button>
</form>

<div class="todo-list">
    {#if todoList.length === 0}
        <p class="empty">Nothing here yet. Add your first item above.</p>
    {:else if pendingCount === 0}
        <p class="empty">Everything is done.</p>
    {:else}
        <ul>
            {#each todoList as item, index}
                {#if !item.done}
                    <li>
                        <label class="item-label">
                            <input type="checkbox" bind:checked={item.done} onchange={updateStorage}>
                            <span class:done={item.done}>{item.text}</span>
                        </label>
                        <button type="button" class="remove-button" aria-label="Remove {item.text}" onclick={() => removeItem(index)}>&times;</button>
                    </li>
                {/if}
            {/each}
        </ul>
    {/if}
</div>

{#if doneList.length > 0}
    <div class="done-list">
        <h2>Done items</h2>
        <ul>
            {#each doneList as item, index}
                <li>{item.text}</li>
            {/each}
        </ul>
        <button type="button" class="clear-button" onclick={removeDone}>Remove done items</button>
    </div>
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

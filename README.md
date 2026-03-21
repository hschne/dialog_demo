# Dialog Demo

A small Rails demo showing how to use Turbo Frames with a native `<dialog>` while keeping the same routes usable as normal full-page pages.

| Modal  | View   |
| ---------- | ---------- |
| <img width="1512" height="982" alt="image" src="https://github.com/user-attachments/assets/3acd4964-4e0e-454a-88c1-59d3c8d19a0d" />  | <img width="1446" height="766" alt="image" src="https://github.com/user-attachments/assets/f87d45a7-1d27-4315-8316-395287ebaf2e" /> |


## Goal

We want the same route to support two presentations.

- **Full-Page Navigation**: visiting `/todos/new`, `/todos/:id`, or `/todos/:id/edit` directly
- **Modal Navigation**: opening those same routes inside a Turbo Frame-backed modal

The tricky part is that some UI belongs only in the full-page view, while some UI belongs only in the modal while sharing some UI elements between both views.

In this demo we use headers (title) to demonstrate how this can be implemented. A specific title is shown only in the full-page layout, and another only in the dialog. The title element can be replaced with whatever you need (buttons,search bars...) in a real application.

## The Core Pattern

### 1. Keep a global dialog in the application layout

File: [`application.html.erb`](app/views/layouts/application.html.erb)

The normal app layout contains:

- the page shell
- a visible page title rendered from `:title`
- a global native `<dialog>`
- an empty `turbo-frame` named `modal`

```html+erb
<main class="page">
  <% if content_for?(:title) %>
    <h1><%= yield :title %></h1>
  <% end %>

  <%= yield %>
</main>

<dialog
  class="modal"
  data-controller="modal"
  data-modal-target="dialog"
  data-action="turbo:frame-load->modal#open click->modal#backdropClose close->modal#clearFrame"
>
  <turbo-frame id="modal"></turbo-frame>
</dialog>
```

---

### 2. Use a separate modal layout for Turbo Frame requests

File: [`modal.html.erb`](app/views/layouts/modal.html.erb)

When a request is made inside the modal frame, Rails uses a dedicated layout.

```html+erb
<%= turbo_frame_tag "modal" do %>
  <section class="dialog-content">
    <div class="dialog-header">
      <div>
        <h2><%= content_for(:dialog_title) %></h2>
        <p>I render only in the modal</p>
      </div>

      <form method="dialog">
        <button type="submit" class="button button--secondary">Close</button>
      </form>
    </div>

    <%= yield %>
  </section>
<% end %>
```

This avoids trying to cram both page and modal markup into the same template and simplifies views.

---

### 3. Pick the layout in the controller

File: [`todos_controller.rb`](app/controllers/todos_controller.rb)

The controller switches layouts depending on whether the request came from a Turbo Frame:

```ruby
class TodosController < ApplicationController
  layout :determine_layout

  private
    def determine_layout
      turbo_frame_request? ? "modal" : "application"
    end
end
```

This is the key to the whole thing working.

---

### 4. Use `content_for` inside the view to feed the right layout slots

Files: [`new.html.erb`](app/views/todos/new.html.erb), [`edit.html.erb`](app/views/todos/edit.html.erb), [`show.html.erb`](app/views/todos/show.html.erb)

```html+erb
<% content_for :title, "Edit in View" %>
<% content_for :dialog_title, "Edit in Modal" %>

<div class="page-form">
  <%= render "form", todo: @todo %>
</div>

<div class="todo-actions">
  <%= link_to "Show this todo", @todo, class: "button button--secondary" %>
  <%= link_to "Back to todos", todos_path, class: "button button--secondary" %>
</div>
```

The same template can define both a page-only title and a modal-only title, while sharing actual content (e.g forms)

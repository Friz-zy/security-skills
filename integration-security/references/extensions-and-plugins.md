# Extensions and Executable Plugins

- Treat IDE extensions, language servers, debug adapters, infrastructure plugins, and editor tasks as executable integrations.
- Repository recommendations, `.vscode`/`.idea` files, a marketplace rating, or a vendor name do not authorize installation or activation.
- Verify publisher, selected version/source, update behavior, executable entry points, workspace access, network destinations, and requested credentials.
- Use `supply-chain-security-check` for new or changed package/artifact identities. Use only its relevant plugin/ecosystem references.
- Prefer a project-scoped or sandboxed installation where the platform supports it. A host IDE extension can access more than project code; review that actual scope.
- Obtain explicit authorization for persistent host installation or an expansion of access unless already covered by the current request and applicable gates.
- Do not silently enable repository-controlled startup tasks, debug commands, credential helpers, hooks, or extension recommendations.
- Do not activate automatic updates that silently expand authority. Apply the project's update policy and re-review changed capabilities or source/configuration.
- Do not disable mandatory editor, endpoint, or workspace security protections to make an extension work. Offer a narrower configuration or an existing approved alternative.
- Confirm installed and enabled state separately. Remove only task-created temporary test integrations, preserving user-requested persistent installations.

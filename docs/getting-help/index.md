---
alias: getting-help
# hide:
#     - toc
#     - navigation
icon: material/help-box
---

# Getting Help

---
Please contact the {{ opsteam.link }} if you have any issues.

## Operational Team

<div class="grid cards" markdown>

{% for member in staff %}

- ![](../{{ staff[member].img }}){: .center .round-image}
  
    <p style="text-align: center;">__{{ staff[member].full }}__</p>

    ---

    <p style="text-align: center;">{{ staff[member].position }}</p>
    <p style="text-align: center;">{{ staff[member].function }}</p>

    ---

    <p style="text-align: center;">:material-phone: {{ staff[member].phone }}</p>

    <p style="text-align: center;">:material-email: [{{ staff[member].email }}](mailto:{{ staff[member].email }})</p>

{% endfor %}

</div>

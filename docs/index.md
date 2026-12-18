# 🌿 Le Livre Vert
*La cuisine végétale, simple et sans complications.*

Bienvenue dans un carnet de recettes végétales faciles, économiques et accessibles à tous.

Ici, pas besoin d'être cuisinier, d'avoir une grande cuisine ou de passer des heures derrière les fourneaux.

**L'objectif : manger bon, varié et simplement, avec peu d'ingrédients, peu de matériel et peu de temps.**

## 🍲 À découvrir

- **Soupes et bouillons** : simples et réconfortants.
- **Salades et crudités** : fraîches et rapides.
- **Légumineuses** : lentilles, pois chiches, haricots...
- **Riz, céréales et pâtes** : des plats faciles au quotidien.
- **Desserts et infusions** : le plaisir sans complications.

## 💚 L'esprit du Livre Vert

Ces recettes sont nées d'une expérience personnelle : apprendre à mieux manger sans compliquer son quotidien.

Certaines sont si simples qu'on se demande pourquoi on n'y avait pas pensé plus tôt !

**Piochez une idée, adaptez-la à vos envies et faites-vous plaisir.**

Bonne découverte !

<p style="font-size: 0.85em; opacity: 0.7; margin-top: 2rem;">
  👁️ Visites totales : <span id="gc-total">...</span>
</p>

<script>
  (function() {
    fetch('https://astro64.goatcounter.com/counter/TOTAL.json')
      .then(function(r) { return r.json(); })
      .then(function(data) {
        var el = document.getElementById('gc-total');
        if (el && data.count) el.textContent = data.count;
      })
      .catch(function() {
        var el = document.getElementById('gc-total');
        if (el) el.parentElement.style.display = 'none';
      });
  })();
</script>

# code-santa-0023


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Recipe Book App</title>
  <style>
    /* 🌈 Global Styles */
    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
    }

    header {
      background: #ff6f61;
      color: white;
      width: 100%;
      padding: 20px 0;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
      border-bottom-left-radius: 20px;
      border-bottom-right-radius: 20px;
    }

    h1 {
      margin: 0;
      font-size: 2rem;
    }

    .container {
      background: white;
      border-radius: 20px;
      padding: 25px;
      margin: 30px auto;
      width: 90%;
      max-width: 700px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
    }

    /* 📋 Form Styles */
    form {
      display: flex;
      flex-direction: column;
    }

    input, textarea, button {
      font-family: inherit;
      margin: 10px 0;
      padding: 12px;
      border-radius: 10px;
      border: 2px solid #ff6f61;
      outline: none;
      font-size: 1rem;
      width: 100%;
      transition: all 0.3s ease;
    }

    input:focus, textarea:focus {
      border-color: #ff3b2e;
      box-shadow: 0 0 8px rgba(255, 107, 92, 0.3);
    }

    button {
      background-color: #ff6f61;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }

    button:hover {
      background-color: #ff3b2e;
      transform: scale(1.03);
    }

    .confirmation {
      background-color: #4caf50;
      color: white;
      padding: 12px;
      border-radius: 10px;
      margin-top: 10px;
      text-align: center;
      display: none;
      animation: fadeIn 0.5s ease-in-out;
    }

    @keyframes fadeIn {
      from {opacity: 0; transform: scale(0.95);}
      to {opacity: 1; transform: scale(1);}
    }

    /* 🍲 Recipe Card Styles */
    .recipe-list {
      margin-top: 25px;
    }

    .recipe-card {
      background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
      border-radius: 15px;
      padding: 20px;
      margin-bottom: 20px;
      color: #333;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      word-wrap: break-word;
    }

    .recipe-card h3 {
      margin-top: 0;
      color: #ff3b2e;
    }

    /* 📱 Responsive Layout */
    @media (max-width: 600px) {
      header h1 {
        font-size: 1.6rem;
      }

      .container {
        width: 95%;
        padding: 20px;
      }

      input, textarea, button {
        font-size: 0.9rem;
      }

      .recipe-card {
        padding: 15px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>🍳 Recipe Book App</h1>
    <p>Your personal cookbook in one place!</p>
  </header>

  <div class="container">
    <h2>Add New Recipe</h2>
    <form id="recipeForm">
      <input type="text" id="title" placeholder="Recipe Title" required>
      <textarea id="ingredients" placeholder="Ingredients (comma separated)" required></textarea>
      <textarea id="instructions" placeholder="Instructions" required></textarea>
      <button type="submit">Add Recipe</button>
    </form>

    <div id="confirmation" class="confirmation">✅ Recipe added successfully!</div>

    <div class="recipe-list" id="recipeList">
      <h2>Saved Recipes</h2>
    </div>
  </div>

  <script>
    const form = document.getElementById('recipeForm');
    const recipeList = document.getElementById('recipeList');
    const confirmation = document.getElementById('confirmation');
    let recipes = [];

    // Load from local storage when page opens
    window.onload = () => {
      const saved = localStorage.getItem('recipes');
      if (saved) {
        recipes = JSON.parse(saved);
        displayRecipes();
      }
    };

    // Add Recipe
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const title = document.getElementById('title').value.trim();
      const ingredients = document.getElementById('ingredients').value.trim();
      const instructions = document.getElementById('instructions').value.trim();

      if (title && ingredients && instructions) {
        const recipe = { title, ingredients, instructions };
        recipes.push(recipe);
        localStorage.setItem('recipes', JSON.stringify(recipes));
        form.reset();
        displayRecipes();
        showConfirmation();
      }
    });

    // Display Recipes
    function displayRecipes() {
      recipeList.innerHTML = '<h2>Saved Recipes</h2>';
      recipes.forEach((r, index) => {
        const div = document.createElement('div');
        div.className = 'recipe-card';
        div.innerHTML = `
          <h3>${r.title}</h3>
          <p><strong>Ingredients:</strong> ${r.ingredients}</p>
          <p>${r.instructions}</p>
          <button onclick="deleteRecipe(${index})" style="background:#d32f2f;">Delete</button>
        `;
        recipeList.appendChild(div);
      });
    }

    // Delete Recipe
    function deleteRecipe(index) {
      recipes.splice(index, 1);
      localStorage.setItem('recipes', JSON.stringify(recipes));
      displayRecipes();
    }

    // Show confirmation message
    function showConfirmation() {
      confirmation.style.display = 'block';
      setTimeout(() => confirmation.style.display = 'none', 2000);
    }
  </script>
</body>
</html>

<svelte:head>
  <title>CSS Filters & Blend Modes Demo</title>
</svelte:head>

<script>
  // Default values for all filters
  const defaults = {
    blur: 0,
    contrast: 100,
    brightness: 100,
    grayscale: 0
  };

  // Svelte v5 state variables using $state()
  let blur = $state(defaults.blur);
  let contrast = $state(defaults.contrast);
  let brightness = $state(defaults.brightness);
  let grayscale = $state(defaults.grayscale);

  // Blend mode for the second image
  let blendMode = $state('normal');

  // Derived filter string → updates automatically when values change
  const filterStyle = $derived(
    `blur(${blur}px) contrast(${contrast}%) brightness(${brightness}%) grayscale(${grayscale}%)`
  );

  // Resets all filters to default when clicking the Reset button
  function resetFilters() {
    blur = defaults.blur;
    contrast = defaults.contrast;
    brightness = defaults.brightness;
    grayscale = defaults.grayscale;
  }
</script>

<main>
  <h1>CSS Filters & Blend Modes</h1>

  <!-- FILTERS SECTION -->
  <section class="filters">
    <h2>Image Filter Playground</h2>

    <!-- Image whose filter is controlled by sliders -->
    <img
      id="demoImage"
      src="https://picsum.photos/400"
      alt="Random placeholder"
      style={`filter: ${filterStyle};`} 
    />

    <div class="controls">
      <!-- Each slider is bound to a Svelte state variable -->
      <label for="blur">Blur</label>
      <input id="blur" type="range" min="0" max="20" bind:value={blur} />

      <label for="contrast">Contrast</label>
      <input id="contrast" type="range" min="50" max="200" bind:value={contrast} />

      <label for="brightness">Brightness</label>
      <input id="brightness" type="range" min="50" max="200" bind:value={brightness} />

      <label for="grayscale">Grayscale</label>
      <input id="grayscale" type="range" min="0" max="100" bind:value={grayscale} />
    </div>

    <!-- Reset filters to original values -->
    <button type="button" onclick={resetFilters}>Reset</button>
  </section>

  <!-- BLEND MODE SECTION -->
  <section class="blend">
    <h2>Blend Mode Demo</h2>

    <div class="blend-box">
      <!-- Background image -->
      <img src="https://picsum.photos/id/1005/400/300" alt="Background" class="bg" />

      <!-- Foreground image that blends with the background -->
      <img
        src="https://picsum.photos/id/1015/400/300"
        alt="Foreground"
        class="fg"
        style={`mix-blend-mode: ${blendMode};`} 
      />
    </div>

    <!-- Dropdown to change blend mode -->
    <label for="blendMode">Blend Mode</label>
    <select id="blendMode" bind:value={blendMode}>
      <option value="normal">normal</option>
      <option value="multiply">multiply</option>
      <option value="screen">screen</option>
      <option value="overlay">overlay</option>
      <option value="difference">difference</option>
      <option value="lighten">lighten</option>
      <option value="darken">darken</option>
    </select>
  </section>
</main>

<style>
  :global(body) {
    font-family: Arial, sans-serif;
    padding: 20px;
    background: #111;
    color: #fff;
  }

  h1,
  h2 {
    text-align: center;
  }

  main {
    max-width: 960px;
    margin: 0 auto 60px;
  }

  /* Filter image styling */
  .filters img {
    display: block;
    width: 350px;
    margin: 0 auto 20px;
    border-radius: 10px;
    transition: filter 120ms ease; /* Smooth filter animation */
  }

  .controls {
    width: 350px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  input[type='range'] {
    accent-color: #f08d49;
  }

  button {
    display: block;
    margin: 15px auto;
    padding: 8px 20px;
    background: #444;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    transition: background 140ms ease;
  }

  button:hover {
    background: #666;
  }

  /* Blend mode example */
  .blend {
    margin-top: 40px;
  }

  .blend-box {
    width: 350px;
    height: 260px;
    margin: 0 auto 20px;
    position: relative;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
  }

  /* Both images overlap in the same position */
  .blend-box img {
    width: 350px;
    height: 260px;
    object-fit: cover;
    position: absolute;
    top: 0;
    left: 0;
  }

  #blendMode {
    display: block;
    margin: 0 auto;
    padding: 8px 15px;
    border-radius: 6px;
    background: #222;
    color: #fff;
    border: 1px solid #444;
  }
</style>

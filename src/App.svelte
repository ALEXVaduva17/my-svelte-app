<script>
  import NetworkGraph from './lib/NetworkGraph.svelte';
  import NodeDetails from './lib/NodeDetails.svelte';

  let selectedNode = $state(null);

  function handleNodeSelect(node) {
    selectedNode = node;
  }
</script>

<div class="app-layout">
  <!-- Header -->
  <header class="app-header">
    <div class="header-content">
      <div class="logo-section">
        <div class="logo-icon">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="5" r="3"/>
            <circle cx="5" cy="19" r="3"/>
            <circle cx="19" cy="19" r="3"/>
            <line x1="12" y1="8" x2="5" y2="16"/>
            <line x1="12" y1="8" x2="19" y2="16"/>
            <line x1="5" y1="19" x2="19" y2="19"/>
          </svg>
        </div>
        <div>
          <h1 class="app-title">Network Explorer</h1>
          <p class="app-subtitle">Vizualizare interactivă a rețelei sociale</p>
        </div>
      </div>
      <div class="tech-badges">
        <span class="badge badge-svelte">Svelte</span>
        <span class="badge badge-tailwind">Tailwind</span>
        <span class="badge badge-vis">Vis.js</span>
        <span class="badge badge-vite">Vite</span>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="main-content">
    <div class="graph-section">
      <div class="section-header">
        <h2 class="section-title">Graful Rețelei</h2>
        <p class="section-desc">Interacționează cu graful — click pe un nod pentru detalii, drag pentru a muta, scroll pentru zoom</p>
      </div>
      <NetworkGraph onNodeSelect={handleNodeSelect} />
    </div>
    <aside class="sidebar">
      <NodeDetails {selectedNode} />
    </aside>
  </main>
</div>

<style>
  .app-layout {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .app-header {
    padding: 16px 32px;
    background: rgba(15, 15, 26, 0.8);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(108, 99, 255, 0.1);
    position: sticky;
    top: 0;
    z-index: 100;
  }

  .header-content {
    max-width: 1440px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .logo-section {
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .logo-icon {
    width: 44px;
    height: 44px;
    background: linear-gradient(135deg, #6c63ff, #e94560);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    box-shadow: 0 4px 15px rgba(108, 99, 255, 0.3);
  }

  .app-title {
    font-size: 20px;
    font-weight: 700;
    color: #e8e8e8;
    margin: 0;
    line-height: 1.2;
  }

  .app-subtitle {
    font-size: 12px;
    color: #a0a0b8;
    margin: 0;
    font-weight: 400;
  }

  .tech-badges {
    display: flex;
    gap: 8px;
  }

  .badge {
    padding: 5px 12px;
    border-radius: 8px;
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    border: 1px solid;
  }

  .badge-svelte {
    color: #ff3e00;
    border-color: rgba(255, 62, 0, 0.3);
    background: rgba(255, 62, 0, 0.08);
  }

  .badge-tailwind {
    color: #06b6d4;
    border-color: rgba(6, 182, 212, 0.3);
    background: rgba(6, 182, 212, 0.08);
  }

  .badge-vis {
    color: #ffc107;
    border-color: rgba(255, 193, 7, 0.3);
    background: rgba(255, 193, 7, 0.08);
  }

  .badge-vite {
    color: #646cff;
    border-color: rgba(100, 108, 255, 0.3);
    background: rgba(100, 108, 255, 0.08);
  }

  .main-content {
    flex: 1;
    display: grid;
    grid-template-columns: 1fr 360px;
    gap: 24px;
    padding: 24px 32px;
    max-width: 1440px;
    margin: 0 auto;
    width: 100%;
  }

  .graph-section {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .section-header {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .section-title {
    font-size: 16px;
    font-weight: 600;
    color: #e8e8e8;
    margin: 0;
  }

  .section-desc {
    font-size: 13px;
    color: #666;
    margin: 0;
  }

  .sidebar {
    display: flex;
    flex-direction: column;
    gap: 16px;
    padding-top: 40px;
  }

  @media (max-width: 1024px) {
    .main-content {
      grid-template-columns: 1fr;
      padding: 16px;
    }

    .sidebar {
      padding-top: 0;
    }

    .tech-badges {
      display: none;
    }

    .app-header {
      padding: 12px 16px;
    }
  }
</style>

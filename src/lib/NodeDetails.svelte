<script>
  let { selectedNode = null } = $props();

  const groupIcons = {
    dev: '💻',
    design: '🎨',
    pm: '📋',
    data: '📊',
  };

  const groupColors = {
    dev: '#6c63ff',
    design: '#e94560',
    pm: '#00d2ff',
    data: '#ffc107',
  };
</script>

{#if selectedNode}
  <div class="details-panel">
    <div class="panel-header">
      <div class="avatar" style="background: {groupColors[selectedNode.group]}; box-shadow: 0 0 20px {groupColors[selectedNode.group]}40;">
        <span class="avatar-icon">{groupIcons[selectedNode.group]}</span>
      </div>
      <div class="header-info">
        <h2 class="person-name">{selectedNode.label}</h2>
        <span class="person-role">{selectedNode.title}</span>
        <span class="person-group" style="color: {groupColors[selectedNode.group]};">{selectedNode.groupLabel}</span>
      </div>
    </div>

    <div class="stats-row">
      <div class="stat-card">
        <span class="stat-value">{selectedNode.connectionCount}</span>
        <span class="stat-label">Conexiuni</span>
      </div>
      <div class="stat-card">
        <span class="stat-value">{groupIcons[selectedNode.group]}</span>
        <span class="stat-label">Departament</span>
      </div>
    </div>

    <div class="connections-section">
      <h3 class="section-title">Conexiuni</h3>
      <div class="connections-list">
        {#each selectedNode.connections as conn}
          <div class="connection-item">
            <span class="conn-dot" style="background: {groupColors[conn.group]};"></span>
            <span class="conn-name">{conn.name}</span>
            <span class="conn-relation">{conn.relation}</span>
          </div>
        {/each}
      </div>
    </div>
  </div>
{:else}
  <div class="details-panel empty-state">
    <div class="empty-icon">🖱️</div>
    <p class="empty-text">Selectează un nod din graf pentru a vedea detaliile</p>
    <p class="empty-hint">Click pe orice persoană din rețea</p>
  </div>
{/if}

<style>
  .details-panel {
    background: linear-gradient(135deg, rgba(22, 33, 62, 0.9), rgba(15, 15, 26, 0.95));
    backdrop-filter: blur(16px);
    border: 1px solid rgba(108, 99, 255, 0.15);
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    animation: slideIn 0.3s ease-out;
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .panel-header {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 20px;
    padding-bottom: 20px;
    border-bottom: 1px solid rgba(108, 99, 255, 0.1);
  }

  .avatar {
    width: 56px;
    height: 56px;
    border-radius: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .avatar-icon {
    font-size: 24px;
  }

  .header-info {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .person-name {
    font-size: 20px;
    font-weight: 700;
    color: #e8e8e8;
    margin: 0;
  }

  .person-role {
    font-size: 13px;
    color: #a0a0b8;
    font-weight: 400;
  }

  .person-group {
    font-size: 12px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-top: 2px;
  }

  .stats-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 20px;
  }

  .stat-card {
    background: rgba(108, 99, 255, 0.08);
    border: 1px solid rgba(108, 99, 255, 0.1);
    border-radius: 12px;
    padding: 14px;
    text-align: center;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .stat-value {
    font-size: 22px;
    font-weight: 700;
    color: #e8e8e8;
  }

  .stat-label {
    font-size: 11px;
    color: #a0a0b8;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    font-weight: 500;
  }

  .connections-section {
    margin-top: 0;
  }

  .section-title {
    font-size: 13px;
    font-weight: 600;
    color: #a0a0b8;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 12px;
  }

  .connections-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .connection-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 12px;
    background: rgba(255, 255, 255, 0.03);
    border-radius: 10px;
    transition: background 0.2s;
  }

  .connection-item:hover {
    background: rgba(108, 99, 255, 0.08);
  }

  .conn-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .conn-name {
    font-size: 14px;
    font-weight: 500;
    color: #e8e8e8;
    flex-grow: 1;
  }

  .conn-relation {
    font-size: 11px;
    color: #a0a0b8;
    padding: 3px 8px;
    background: rgba(108, 99, 255, 0.1);
    border-radius: 6px;
    font-weight: 500;
  }

  .empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 300px;
    text-align: center;
    gap: 12px;
  }

  .empty-icon {
    font-size: 40px;
    margin-bottom: 4px;
    opacity: 0.6;
  }

  .empty-text {
    font-size: 15px;
    color: #a0a0b8;
    font-weight: 500;
  }

  .empty-hint {
    font-size: 13px;
    color: #666;
    font-weight: 400;
  }
</style>

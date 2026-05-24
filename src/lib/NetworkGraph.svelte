<script>
  import { onMount, onDestroy } from 'svelte';
  import { Network } from 'vis-network';
  import { DataSet } from 'vis-data';

  let { onNodeSelect = () => {} } = $props();

  let container;
  let network;

  const people = [
    { id: 1, label: 'Alex', group: 'dev', title: 'Full-Stack Developer' },
    { id: 2, label: 'Maria', group: 'design', title: 'UI/UX Designer' },
    { id: 3, label: 'Andrei', group: 'dev', title: 'Backend Developer' },
    { id: 4, label: 'Elena', group: 'pm', title: 'Project Manager' },
    { id: 5, label: 'Mihai', group: 'dev', title: 'Frontend Developer' },
    { id: 6, label: 'Sofia', group: 'design', title: 'Graphic Designer' },
    { id: 7, label: 'Dan', group: 'data', title: 'Data Scientist' },
    { id: 8, label: 'Ioana', group: 'pm', title: 'Scrum Master' },
    { id: 9, label: 'Radu', group: 'data', title: 'ML Engineer' },
    { id: 10, label: 'Ana', group: 'dev', title: 'DevOps Engineer' },
    { id: 11, label: 'Vlad', group: 'design', title: 'Motion Designer' },
    { id: 12, label: 'Diana', group: 'data', title: 'Data Analyst' },
  ];

  const connections = [
    { from: 1, to: 2, label: 'colaborează' },
    { from: 1, to: 3, label: 'mentorat' },
    { from: 1, to: 5, label: 'echipă' },
    { from: 2, to: 6, label: 'echipă' },
    { from: 2, to: 11, label: 'echipă' },
    { from: 3, to: 7, label: 'proiect' },
    { from: 3, to: 10, label: 'colaborează' },
    { from: 4, to: 1, label: 'coordonează' },
    { from: 4, to: 8, label: 'echipă' },
    { from: 4, to: 2, label: 'coordonează' },
    { from: 5, to: 2, label: 'colaborează' },
    { from: 5, to: 11, label: 'proiect' },
    { from: 7, to: 9, label: 'echipă' },
    { from: 7, to: 12, label: 'mentorat' },
    { from: 8, to: 3, label: 'coordonează' },
    { from: 9, to: 12, label: 'colaborează' },
    { from: 10, to: 9, label: 'proiect' },
    { from: 6, to: 4, label: 'raportează' },
  ];

  const groupColors = {
    dev: { background: '#6c63ff', border: '#8b83ff', highlight: { background: '#8b83ff', border: '#a9a3ff' } },
    design: { background: '#e94560', border: '#f06878', highlight: { background: '#f06878', border: '#f59caa' } },
    pm: { background: '#00d2ff', border: '#33ddff', highlight: { background: '#33ddff', border: '#66e8ff' } },
    data: { background: '#ffc107', border: '#ffd54f', highlight: { background: '#ffd54f', border: '#ffe082' } },
  };

  const groupLabels = {
    dev: 'Dezvoltare',
    design: 'Design',
    pm: 'Management',
    data: 'Date & AI',
  };

  onMount(() => {
    const nodes = new DataSet(
      people.map(p => ({
        id: p.id,
        label: p.label,
        title: `${p.label}\n${p.title}`,
        color: groupColors[p.group],
        font: { color: '#ffffff', size: 14, face: 'Inter', bold: { color: '#ffffff' } },
        size: 30,
        shape: 'dot',
        borderWidth: 2,
        shadow: {
          enabled: true,
          color: groupColors[p.group].background,
          size: 15,
          x: 0,
          y: 0,
        },
      }))
    );

    const edges = new DataSet(
      connections.map((c, i) => ({
        id: i,
        from: c.from,
        to: c.to,
        label: c.label,
        color: { color: 'rgba(255,255,255,0.15)', highlight: '#6c63ff', hover: '#6c63ff' },
        font: { color: '#a0a0b8', size: 10, face: 'Inter', strokeWidth: 3, strokeColor: '#0f0f1a' },
        width: 1.5,
        smooth: { type: 'continuous', roundness: 0.3 },
        arrows: { to: { enabled: true, scaleFactor: 0.5, type: 'arrow' } },
      }))
    );

    const options = {
      nodes: {
        chosen: {
          node: (values) => {
            values.size = 38;
            values.borderWidth = 3;
            values.shadowSize = 25;
          }
        }
      },
      physics: {
        enabled: true,
        solver: 'forceAtlas2Based',
        forceAtlas2Based: {
          gravitationalConstant: -40,
          centralGravity: 0.005,
          springLength: 150,
          springConstant: 0.04,
          damping: 0.4,
          avoidOverlap: 0.5,
        },
        stabilization: {
          enabled: true,
          iterations: 200,
          updateInterval: 25,
        },
      },
      interaction: {
        hover: true,
        tooltipDelay: 200,
        hideEdgesOnDrag: false,
        multiselect: false,
        navigationButtons: false,
        keyboard: false,
        zoomView: true,
        dragView: true,
      },
      edges: {
        selectionWidth: 2,
        hoverWidth: 2,
      },
    };

    network = new Network(container, { nodes, edges }, options);

    network.on('click', (params) => {
      if (params.nodes.length > 0) {
        const nodeId = params.nodes[0];
        const person = people.find(p => p.id === nodeId);
        const personConnections = connections
          .filter(c => c.from === nodeId || c.to === nodeId)
          .map(c => {
            const otherId = c.from === nodeId ? c.to : c.from;
            const other = people.find(p => p.id === otherId);
            return { name: other.label, relation: c.label, group: other.group };
          });

        onNodeSelect({
          ...person,
          groupLabel: groupLabels[person.group],
          connections: personConnections,
          connectionCount: personConnections.length,
        });
      } else {
        onNodeSelect(null);
      }
    });

    network.on('stabilizationIterationsDone', () => {
      network.setOptions({ physics: { enabled: true } });
    });
  });

  onDestroy(() => {
    if (network) {
      network.destroy();
    }
  });
</script>

<div class="graph-wrapper">
  <div bind:this={container} class="graph-container"></div>
  <div class="graph-legend">
    {#each Object.entries(groupLabels) as [key, label]}
      <div class="legend-item">
        <span class="legend-dot" style="background-color: {groupColors[key].background}; box-shadow: 0 0 8px {groupColors[key].background};"></span>
        <span class="legend-label">{label}</span>
      </div>
    {/each}
  </div>
</div>

<style>
  .graph-wrapper {
    position: relative;
    width: 100%;
    height: 600px;
    border-radius: 16px;
    overflow: hidden;
    background: linear-gradient(135deg, rgba(22, 33, 62, 0.8), rgba(15, 15, 26, 0.9));
    border: 1px solid rgba(108, 99, 255, 0.15);
    box-shadow: 
      0 4px 30px rgba(0, 0, 0, 0.3),
      inset 0 1px 0 rgba(255, 255, 255, 0.05);
  }

  .graph-container {
    width: 100%;
    height: 100%;
  }

  .graph-legend {
    position: absolute;
    bottom: 16px;
    left: 16px;
    display: flex;
    gap: 16px;
    padding: 10px 16px;
    background: rgba(15, 15, 26, 0.85);
    backdrop-filter: blur(12px);
    border-radius: 10px;
    border: 1px solid rgba(108, 99, 255, 0.15);
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .legend-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .legend-label {
    font-size: 12px;
    color: #a0a0b8;
    font-weight: 500;
  }
</style>

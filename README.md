<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoPlanner - Planejamento Sustentável</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #e8f5e8; font-family: Arial, sans-serif; }
        .eco-header { background-color: #4caf50; color: white; padding: 20px; text-align: center; }
        .form-section { margin: 20px; }
    </style>
</head>
<body>
    <div class="eco-header">
        <h1>EcoPlanner</h1>
        <p>Rastreie seus hábitos ecológicos e viva de forma sustentável!</p>
    </div>

    <div class="container form-section">
        <h2>Calcule Sua Pegada de Carbono Diária</h2>
        <form id="ecoForm">
            <div class="mb-3">
                <label for="energy" class="form-label">Consumo de Energia (kWh/dia):</label>
                <input type="number" class="form-control" id="energy" placeholder="Ex: 10">
            </div>
            <div class="mb-3">
                <label for="transport" class="form-label">Km de Transporte Motorizado/dia:</label>
                <input type="number" class="form-control" id="transport" placeholder="Ex: 20">
            </div>
            <button type="button" class="btn btn-success" onclick="calculateFootprint()">Calcular</button>
        </form>
        <div id="result" class="mt-3"></div>
    </div>

    <div class="container">
        <h2>Dicas Personalizadas</h2>
        <div id="tips"></div>
    </div>

    <script>
        function calculateFootprint() {
            const energy = parseFloat(document.getElementById('energy').value) || 0;
            const transport = parseFloat(document.getElementById('transport').value) || 0;
            // Fórmula simples: Energia * 0.4 + Transporte * 0.2 (em kg CO2)
            const footprint = (energy * 0.4) + (transport * 0.2);
            document.getElementById('result').innerHTML = `<p>Sua pegada de carbono estimada: <strong>${footprint.toFixed(2)} kg CO2/dia</strong></p>`;
            
            // Dicas básicas baseadas nos dados
            let tips = "";
            if (footprint > 5) {
                tips = "<p>Dica: Tente usar transporte público ou bike para reduzir emissões. Receita vegana: Salada de quinoa com legumes!</p>";
            } else {
                tips = "<p>Ótimo! Continue assim. Dica: Compre produtos orgânicos locais.</p>";
            }
            document.getElementById('tips').innerHTML = tips;
        }
    </script>
</body>
</html>

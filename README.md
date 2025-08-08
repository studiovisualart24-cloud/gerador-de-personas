<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerador de Personas e Estratégias</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .loading-spinner {
            border: 4px solid rgba(255, 255, 255, 0.3);
            border-top: 4px solid #fff;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .modal {
            display: none;
            position: fixed;
            z-index: 100;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.4);
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background-color: #fff;
            padding: 2.5rem;
            border-radius: 1.5rem;
            text-align: center;
            max-width: 90%;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
    </style>
</head>
<body class="bg-gray-100 flex flex-col items-center p-4 min-h-screen">
    <div class="bg-white rounded-3xl shadow-2xl p-6 md:p-10 w-full max-w-2xl mt-8">
        <div class="text-center mb-8">
            <img src="https://storage.googleapis.com/gcs-cbl-generative-ai-data-us-central1/uploaded%3ARet%C3%A2ngulo%2011.png-9bd0f838-cbd1-4d2e-9f87-9647e13f2f00" alt="Logo SG Gráfic Design" class="w-32 h-32 mx-auto mb-4 object-cover">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-900">Gerador de Personas e Estratégias</h1>
            <p class="text-gray-500 mt-2">Crie a sua persona e plano de marketing digital com IA.</p>
        </div>

        <div class="space-y-6">
            <div>
                <label for="empresa" class="block text-sm font-medium text-gray-700">Nome ou Descrição da Empresa:</label>
                <textarea id="empresa" rows="2" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: SG Gráfic Design, uma agência de design..."></textarea>
            </div>
            <div>
                <label for="publico" class="block text-sm font-medium text-gray-700">Público-Alvo:</label>
                <textarea id="publico" rows="3" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: Pequenos e médios empresários que precisam de uma identidade visual..."></textarea>
            </div>
            <div>
                <label for="objetivos" class="block text-sm font-medium text-gray-700">Objetivos de Marketing:</label>
                <textarea id="objetivos" rows="2" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: Aumentar a base de clientes, gerar mais leads, criar um portfólio online..."></textarea>
            </div>
            <div>
                <label for="problemas" class="block text-sm font-medium text-gray-700">Problemas que a empresa resolve para o cliente:</label>
                <textarea id="problemas" rows="2" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: Ajuda empresas a criar uma marca forte e profissional que se destaque..."></textarea>
            </div>
            <div>
                <label for="diferenciais" class="block text-sm font-medium text-gray-700">Diferenciais da empresa:</label>
                <textarea id="diferenciais" rows="2" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: Atendimento personalizado, prazos de entrega rápidos, foco em design moderno e elegante..."></textarea>
            </div>
            <div>
                <label for="canais" class="block text-sm font-medium text-gray-700">Canais de comunicação e vendas atuais:</label>
                <textarea id="canais" rows="2" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: WhatsApp, Instagram, Google Meu Negócio..."></textarea>
            </div>
            <div>
                <label for="telefone" class="block text-sm font-medium text-gray-700">Telefone para contato:</label>
                <input type="tel" id="telefone" class="mt-1 block w-full px-3 py-2 bg-white border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-red-500 focus:border-red-500 sm:text-sm" placeholder="Ex: 31974019948" value="31974019948">
            </div>
        </div>

        <button id="generate-button" class="mt-8 w-full py-3 px-6 bg-red-600 hover:bg-red-700 text-white text-xl font-bold rounded-xl shadow-lg transition-transform duration-200 transform hover:scale-105 flex items-center justify-center">
            <span id="button-text">Gerar Persona e Estratégia</span>
            <div id="loading-spinner" class="loading-spinner hidden"></div>
        </button>

        <div id="results-container" class="mt-10 p-6 bg-gray-50 rounded-2xl shadow-inner hidden">
            <h2 class="text-2xl font-bold text-gray-900 mb-4">Resultado</h2>
            <div id="results-content" class="prose max-w-none">
                <!-- Conteúdo gerado será injetado aqui -->
            </div>
        </div>
    </div>

    <!-- Modal de mensagem -->
    <div id="message-modal" class="modal">
        <div class="modal-content">
            <h3 class="text-2xl font-bold text-red-600 mb-4">Chave de API ausente!</h3>
            <p class="text-gray-700">Por favor, insira sua chave de API do Gemini no código para usar a ferramenta.</p>
            <button onclick="closeModal()" class="mt-6 py-2 px-6 bg-red-600 text-white font-semibold rounded-lg hover:bg-red-700 transition-colors">
                Entendido
            </button>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Insira sua chave de API do Google Gemini aqui para usar a ferramenta.
            // Para obter uma chave, acesse https://aistudio.google.com/app/apikey
            const userApiKey = ""; /* curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent" \
  -H 'Content-Type: application/json' \
  -H 'X-goog-api-key: GEMINI_API_KEY' \
  -X POST \
  -d '{
    "contents": [
      {
        "parts": [
          {
            "text": "Explain how AI works in a few words"
          }
        ]
      }
    ]
  }' */

            const empresaInput = document.getElementById('empresa');
            const publicoInput = document.getElementById('publico');
            const objetivosInput = document.getElementById('objetivos');
            const problemasInput = document.getElementById('problemas');
            const diferenciaisInput = document.getElementById('diferenciais');
            const canaisInput = document.getElementById('canais');
            const telefoneInput = document.getElementById('telefone');

            const generateButton = document.getElementById('generate-button');
            const buttonText = document.getElementById('button-text');
            const loadingSpinner = document.getElementById('loading-spinner');
            const resultsContainer = document.getElementById('results-container');
            const resultsContent = document.getElementById('results-content');
            const messageModal = document.getElementById('message-modal');

            // Função para mostrar o modal
            function showModal(message) {
                const modalText = messageModal.querySelector('p');
                modalText.textContent = message;
                messageModal.style.display = 'flex';
            }

            // Função para fechar o modal
            window.closeModal = () => {
                messageModal.style.display = 'none';
            };

            generateButton.addEventListener('click', async () => {

                if (!userApiKey) {
                    showModal('Para usar a ferramenta em seu próprio site, você precisa inserir sua chave de API no código. Consulte as instruções no arquivo.');
                    return;
                }

                const empresa = empresaInput.value.trim();
                const publico = publicoInput.value.trim();
                const objetivos = objetivosInput.value.trim();
                const problemas = problemasInput.value.trim();
                const diferenciais = diferenciaisInput.value.trim();
                const canais = canaisInput.value.trim();
                const telefone = telefoneInput.value.trim();


                if (!empresa || !publico || !objetivos || !problemas || !diferenciais || !canais || !telefone) {
                    showModal('Por favor, preencha todos os campos para gerar a persona e a estratégia.');
                    return;
                }

                buttonText.textContent = 'Gerando...';
                loadingSpinner.classList.remove('hidden');
                generateButton.disabled = true;
                resultsContainer.classList.add('hidden');

                try {
                    const prompt = `
                    Com base nas seguintes informações de negócio, crie uma persona de marketing detalhada e uma estratégia de marketing digital completa e prática. O resultado deve ser formatado em Markdown.

                    Informações do Negócio:
                    - **Empresa:** ${empresa}
                    - **Público-alvo:** ${publico}
                    - **Objetivos de Marketing:** ${objetivos}
                    - **Problemas que a empresa resolve para o cliente:** ${problemas}
                    - **Diferenciais da empresa:** ${diferenciais}
                    - **Canais de comunicação e vendas atuais:** ${canais}
                    - **Telefone para contato:** ${telefone}

                    Estruture a resposta da seguinte forma:
                    ## 🎯 Persona de Marketing
                    - **Nome:** [Nome da persona]
                    - **Idade:** [Idade]
                    - **Ocupação:** [Ocupação]
                    - **Localização:** [Localização]
                    - **Interesses e Hobbies:** [Interesses e Hobbies]
                    - **Dores e Desafios:** [Dores e Desafios]
                    - **Objetivos e Motivações:** [Objetivos e Motivações]
                    - **Canais de Comunicação Preferidos:** [Canais]
                    - **Frase Típica:** "[Frase]"

                    ## 📈 Estratégia de Marketing Digital
                    Crie um plano de marketing digital com foco nas mídias sociais, conteúdo e anúncios pagos. Inclua sugestões específicas de canais, tipos de conteúdo e uma chamada para ação.
                    `;

                    const chatHistory = [{ role: "user", parts: [{ text: prompt }] }];
                    const payload = { contents: chatHistory };
                    const apiKey = userApiKey;
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

                    let response;
                    let retries = 0;
                    const maxRetries = 5;
                    const initialDelay = 1000; // 1 second

                    while (retries < maxRetries) {
                        try {
                            response = await fetch(apiUrl, {
                                method: 'POST',
                                headers: { 'Content-Type': 'application/json' },
                                body: JSON.stringify(payload)
                            });
                            if (response.status === 429) {
                                const delay = initialDelay * Math.pow(2, retries);
                                retries++;
                                await new Promise(resolve => setTimeout(resolve, delay));
                                continue;
                            }
                            break;
                        } catch (error) {
                            console.error('Fetch attempt failed:', error);
                            const delay = initialDelay * Math.pow(2, retries);
                            retries++;
                            await new Promise(resolve => setTimeout(resolve, delay));
                        }
                    }

                    if (!response || !response.ok) {
                        throw new Error(`API request failed with status: ${response ? response.status : 'No response'}`);
                    }

                    const result = await response.json();
                    
                    const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                    
                    if (text) {
                        resultsContent.innerHTML = marked.parse(text);
                        resultsContainer.classList.remove('hidden');
                    } else {
                        resultsContent.innerHTML = '<p class="text-red-500">Não foi possível gerar a persona. Tente novamente.</p>';
                        resultsContainer.classList.remove('hidden');
                    }
                } catch (error) {
                    console.error('Erro ao gerar a persona:', error);
                    resultsContent.innerHTML = '<p class="text-red-500">Ocorreu um erro. Por favor, verifique sua conexão e tente novamente.</p>';
                    resultsContainer.classList.remove('hidden');
                } finally {
                    buttonText.textContent = 'Gerar Persona e Estratégia';
                    loadingSpinner.classList.add('hidden');
                    generateButton.disabled = false;
                }
            });
        });
    </script>
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
</body>
</html>

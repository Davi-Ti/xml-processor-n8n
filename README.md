# 📊 XML Fiscal Document Processor

> Automação inteligente para processamento de documentos fiscais XML (NFe, NFSe, CTe, MDFe) com geração automática de relatórios Excel

[![N8N](https://img.shields.io/badge/N8N-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Made with](https://img.shields.io/badge/Made%20with-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://www.javascript.com/)

## 🎯 Problema Resolvido

Empresas lidam diariamente com centenas de documentos fiscais XML de diferentes tipos e origens:
- **Fiscal**: NFSe emitidas sem relatório consolidado no portal
- **Compras**: NFes de fornecedores precisam ser validadas antes do lançamento
- **Logística**: CTes e MDFes de terceiros sem consolidação
- **Contabilidade**: Documentos externos para manifestação

**A dor**: Processar manualmente ou desenvolver sistemas complexos para cada tipo de documento.

## 💡 A Solução

Sistema automatizado que transforma XMLs em relatórios Excel prontos para análise:

```
📁 Pasta Monitorada
    ↓
🤖 Detecção Automática (ZIP ou Pasta)
    ↓
⚙️ Processamento Inteligente
    ↓
📊 Excel Consolidado
```

### Como Funciona

1. **Arraste** um ZIP com XMLs (ou pasta) para o diretório monitorado
2. **Aguarde** 2-3 segundos (processamento automático)
3. **Receba** um Excel consolidado com todos os dados estruturados

**Simples assim!** ✨

## 🚀 Características

### 📄 Suporte Completo a Documentos Fiscais

- ✅ **NFe** - Nota Fiscal Eletrônica
- ✅ **NFSe** - Nota Fiscal de Serviço Eletrônica
- ✅ **CTe** - Conhecimento de Transporte Eletrônico
- ✅ **MDFe** - Manifesto de Documentos Fiscais Eletrônico

### 🔍 Detecção Inteligente de Status

O sistema identifica automaticamente:
- ✅ **Autorizado** - Documento válido e autorizado
- ❌ **Cancelado** - Detecta cancelamentos e eventos
- ⚠️ **Denegado** - Identifica documentos denegados
- 📝 **Sem Protocolo** - Documentos gerados mas não enviados
- 🕒 **Extemporâneo** - Notas autorizadas/canceladas fora do prazo

### 📊 Dados Extraídos Automaticamente

**Informações Gerais:**
- Tipo de documento
- Status e motivo
- Número, série e chave de acesso
- Data de emissão
- Valores totais
- Protocolo de autorização

**CTe Específico:**
- Tipo (Normal/Complementar/Substituto)
- Remetente, destinatário e tomador
- UF/Cidade origem e destino
- Peso da carga
- Referência a CTe original (quando aplicável)

**MDFe Específico:**
- Placa do cavalo e carretas
- Nome do motorista
- Valor do contrato

**NFe/NFSe Específico:**
- Emitente e destinatário
- Transportador (NFe)
- Descrição do serviço (NFSe)

## 🛠️ Desafios Técnicos Resolvidos

### 1. Performance com Grandes Volumes
**Problema**: ZIPs com 300+ arquivos travavam o processamento
**Solução**: Implementação de streaming de dados e processamento batch

### 2. Sincronização de Arquivos
**Problema**: Sistema processava antes da cópia de arquivos terminar
**Solução**: Script Bash de estabilização que aguarda conclusão da escrita

### 3. Estruturas XML Variadas
**Problema**: Cada tipo de documento tem estrutura XML diferente
**Solução**: Parser inteligente com detecção automática de tipo e extração contextual

### 4. Tratamento de Erros
**Problema**: XMLs corrompidos ou eventos especiais causavam falhas
**Solução**: Try-catch robusto com categorização de erros e continuidade do processo

## 📋 Pré-requisitos

- [N8N](https://n8n.io/) (self-hosted ou cloud)
- Node.js 16+ (para N8N)
- Sistema Linux/Unix (para comandos bash)
- Permissões de leitura/escrita no diretório `/home/xml_data`

## 🚀 Instalação

### 1. Clone o Repositório

```bash
git clone https://github.com/Davi-Ti/xml-processor-n8n.git
cd xml-processor-n8n
```

### 2. Configure o N8N

Se ainda não tem o N8N instalado:

```bash
npm install n8n -g
```

### 3. Importe o Workflow

1. Acesse o N8N (http://localhost:5678)
2. Vá em **Workflows** → **Import from File**
3. Selecione o arquivo `workflows/xml-processor-workflow.json`
4. Clique em **Import**

### 4. Configure o Diretório

```bash
# Criar diretório de processamento
mkdir -p /home/xml_data

# Ajustar permissões
chmod 755 /home/xml_data
```

### 5. Ative o Workflow

No N8N, clique em **Activate** no workflow importado.

## 📖 Como Usar

### Processamento de ZIP

1. Prepare seus XMLs em um arquivo ZIP
2. Copie o ZIP para `/home/xml_data/`
3. Aguarde o processamento (2-5 segundos para 100 arquivos)
4. Encontre o Excel gerado: `Relatorio_[nome-do-zip].xlsx`

### Processamento de Pasta

1. Crie uma pasta em `/home/xml_data/minha_pasta/`
2. Copie seus XMLs para dentro da pasta
3. Sistema detecta automaticamente quando cópia terminar
4. Excel gerado: `Relatorio_minha_pasta.xlsx`

### Exemplo Prático

```bash
# Copiar ZIP
cp documentos_janeiro.zip /home/xml_data/

# Resultado (após 3 segundos)
# /home/xml_data/Relatorio_documentos_janeiro.xlsx
```

## 🏗️ Arquitetura do Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  Local File Trigger                                          │
│  (Monitora /home/xml_data)                                   │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│  Wait (2s) → Localizar → Preparar Lista → Tem Arquivos?     │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│  Loop de Processamento                                       │
│  ├─ Definir Nomes                                            │
│  ├─ Verificar se já foi processado                           │
│  └─ Decidir: ZIP ou Pasta?                                   │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   ┌────────┐        ┌──────────────┐
   │  ZIP   │        │    PASTA     │
   │ Ler +  │        │ Aguardar     │
   │Extrair │        │Estabilização │
   └────┬───┘        └──────┬───────┘
        │                   │
        └─────────┬─────────┘
                  ▼
┌─────────────────────────────────────────────────────────────┐
│  Processar XML (Parser Inteligente)                          │
│  ├─ Detectar tipo (NFe/NFSe/CTe/MDFe)                        │
│  ├─ Identificar status                                       │
│  ├─ Extrair dados estruturados                               │
│  └─ Formatar valores/datas                                   │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│  Criar Excel → Salvar em /home/xml_data                      │
└─────────────────────────────────────────────────────────────┘
```

## 🔧 Customização

### Alterar Diretório de Processamento

Edite o workflow e substitua `/home/xml_data` pelo seu caminho:
- Node "Local File Trigger"
- Node "1. Localizar (ZIP ou Pasta)"
- Node "5. Definir Nomes"

### Adicionar Novos Tipos de Documento

No node "10. Processar XML", adicione uma nova condição:

```javascript
else if (xml.includes('<SeuDocumento')) {
    doc = {
        tipo: 'SeuTipo',
        // ... seus campos
    };
}
```

### Modificar Tempo de Espera

No node "Wait", ajuste o valor de `amount` (em segundos).

## 📊 Estrutura do Excel Gerado

O Excel gerado contém as seguintes colunas (varia por tipo de documento):

| Coluna | Descrição |
|--------|-----------|
| **tipo** | Tipo do documento (NFe, NFSe, CTe, MDFe) |
| **status_documento** | Status atual do documento |
| **motivo_status** | Razão do status (quando aplicável) |
| **protocolo** | Número do protocolo de autorização |
| **arquivo** | Nome do arquivo XML original |
| **chave** | Chave de acesso do documento |
| **numero** | Número do documento |
| **serie** | Série do documento |
| **data_emissao** | Data/hora de emissão |
| **valor_total** | Valor total do documento |
| **emitente_nome** | Nome do emitente |
| **emitente_cnpj** | CNPJ do emitente |
| ... | Campos específicos por tipo |

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abrir um Pull Request

## 📝 Roadmap

- [ ] Suporte a mais tipos de documentos fiscais
- [ ] Interface web para upload de arquivos
- [ ] Validação de schema XML
- [ ] Geração de relatórios em PDF
- [ ] Dashboard de estatísticas
- [ ] Integração com sistemas ERP

## 🐛 Problemas Conhecidos

- Arquivos ZIP protegidos por senha não são suportados
- XMLs com encoding diferente de UTF-8 podem apresentar caracteres estranhos
- Limite recomendado: 500 arquivos por processamento

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👤 Autor

**Davi Oliveira**
- LinkedIn: [@davi-network](https://www.linkedin.com/in/davi-network/)
- GitHub: [@Davi-Ti](https://github.com/Davi-Ti)
- Email: davi.network@outlook.com

## 🙏 Agradecimentos

- [N8N](https://n8n.io/) - Plataforma de automação incrível
- Comunidade open-source - Pelas ferramentas e inspiração

---

<div align="center">

**⭐ Se este projeto foi útil para você, considere dar uma estrela!**

*Feito com ☕ e muito JavaScript*

</div>

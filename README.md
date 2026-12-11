<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portal de Suporte | QuintoAndar</title>
  <meta name="description" content="Central de atendimento, SAC, Ouvidoria e suporte QuintoAndar. Canal autorizado de divulgação e indicação.">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --azul: #3957BD;
      --azul-escuro: #2438A1;
      --azul-claro: #E8EEFB;
      --cinza: #333333;
      --cinza-medio: #666666;
      --cinza-claro: #F5F7FA;
      --branco: #FFFFFF;
      --borda: #D0D5DD;
      --radius: 12px;
      --shadow: 0 4px 20px rgba(57, 87, 189, 0.08);
    }
    html { scroll-behavior: smooth; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      color: var(--cinza);
      line-height: 1.6;
      background: var(--branco);
    }
    .container { width: 100%; max-width: 1100px; margin: 0 auto; padding: 0 20px; }
    .header {
      background: var(--branco);
      border-bottom: 1px solid var(--borda);
      position: sticky; top: 0; z-index: 100;
      box-shadow: 0 1px 4px rgba(0,0,0,0.04);
    }
    .header-inner {
      display: flex; align-items: center; justify-content: space-between; height: 64px;
    }
    .logo { height: 28px; width: auto; }
    .nav { display: flex; gap: 20px; flex-wrap: wrap; }
    .nav a {
      text-decoration: none; color: var(--cinza); font-size: 14px; font-weight: 500; transition: color 0.2s;
    }
    .nav a:hover { color: var(--azul); }
    .hero {
      background: linear-gradient(135deg, var(--azul) 0%, var(--azul-escuro) 100%);
      color: var(--branco); padding: 64px 0 56px; text-align: center;
    }
    .hero h1 { font-size: 32px; font-weight: 700; margin-bottom: 12px; letter-spacing: -0.5px; }
    .hero-subtitle { font-size: 17px; opacity: 0.9; margin-bottom: 28px; }
    .hero-badges { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; }
    .badge {
      background: rgba(255,255,255,0.18); border: 1px solid rgba(255,255,255,0.3);
      padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 500;
    }
    .section { padding: 56px 0; }
    .section-alt { background: var(--cinza-claro); }
    .section h2 { font-size: 26px; color: var(--azul); margin-bottom: 8px; text-align: center; }
    .section-desc {
      text-align: center; color: var(--cinza-medio); margin-bottom: 36px;
      max-width: 600px; margin-left: auto; margin-right: auto;
    }
    .cards {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px;
    }
    .card {
      background: var(--branco); border: 1px solid var(--borda); border-radius: var(--radius);
      padding: 28px 24px; text-align: center; box-shadow: var(--shadow);
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .card:hover { transform: translateY(-3px); box-shadow: 0 8px 28px rgba(57, 87, 189, 0.12); }
    .card-icon { font-size: 32px; margin-bottom: 12px; }
    .card h3 { font-size: 17px; margin-bottom: 8px; color: var(--cinza); }
    .card p { font-size: 14px; color: var(--cinza-medio); margin-bottom: 18px; }
    .btn {
      display: inline-block; padding: 10px 20px; border-radius: 8px; font-size: 14px; font-weight: 600;
      text-decoration: none; border: 2px solid var(--azul); color: var(--azul); background: transparent;
      cursor: pointer; transition: all 0.2s;
    }
    .btn:hover { background: var(--azul); color: var(--branco); }
    .btn-primary {
      background: var(--azul); color: var(--branco); border-color: var(--azul);
      width: 100%; padding: 14px; font-size: 15px;
    }
    .btn-primary:hover { background: var(--azul-escuro); border-color: var(--azul-escuro); }
    .btn-whatsapp { border-color: #25D366; color: #25D366; }
    .btn-whatsapp:hover { background: #25D366; color: var(--branco); }
    .info-box {
      background: var(--branco); border: 1px solid var(--borda); border-radius: var(--radius);
      padding: 32px; max-width: 700px; margin: 0 auto; box-shadow: var(--shadow);
    }
    .info-box h3 { font-size: 18px; margin-bottom: 16px; color: var(--azul); }
    .info-box ul { margin-left: 20px; margin-bottom: 20px; }
    .info-box li { margin-bottom: 8px; font-size: 15px; }
    .note {
      font-size: 13px; color: var(--cinza-medio); border-top: 1px solid var(--borda);
      padding-top: 16px; margin-top: 8px;
    }
    .contact-form {
      max-width: 640px; margin: 0 auto; background: var(--branco); padding: 32px;
      border-radius: var(--radius); border: 1px solid var(--borda); box-shadow: var(--shadow);
    }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .form-group { margin-bottom: 16px; }
    .form-group label {
      display: block; font-size: 13px; font-weight: 600; margin-bottom: 6px; color: var(--cinza);
    }
    .form-group input, .form-group select, .form-group textarea {
      width: 100%; padding: 11px 14px; border: 1px solid var(--borda); border-radius: 8px;
      font-size: 14px; font-family: inherit; transition: border-color 0.2s;
    }
    .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
      outline: none; border-color: var(--azul); box-shadow: 0 0 0 3px rgba(57, 87, 189, 0.12);
    }
    .form-success {
      max-width: 640px; margin: 20px auto 0; background: #ECFDF3; border: 1px solid #A6F4C5;
      color: #027A48; padding: 16px 20px; border-radius: 8px; text-align: center; font-weight: 500;
    }
    .disclaimer {
      background: #FFF8E6; border-top: 1px solid #F5E0A3; border-bottom: 1px solid #F5E0A3; padding: 36px 0;
    }
    .disclaimer h3 { font-size: 16px; color: #B54708; margin-bottom: 12px; }
    .disclaimer p { font-size: 13px; color: #7A2E0E; margin-bottom: 10px; line-height: 1.55; }
    .privacy {
      background: var(--cinza-claro); padding: 56px 0;
    }
    .privacy-content {
      max-width: 800px; margin: 0 auto; background: var(--branco); padding: 40px;
      border-radius: var(--radius); border: 1px solid var(--borda); box-shadow: var(--shadow);
    }
    .privacy-content h2 {
      font-size: 26px; color: var(--azul); margin-bottom: 8px; text-align: left;
    }
    .privacy-content .update {
      font-size: 13px; color: var(--cinza-medio); margin-bottom: 28px;
    }
    .privacy-content h3 {
      font-size: 17px; color: var(--azul); margin-top: 28px; margin-bottom: 10px;
    }
    .privacy-content p, .privacy-content li {
      font-size: 14px; color: var(--cinza); margin-bottom: 10px; line-height: 1.6;
    }
    .privacy-content ul { margin-left: 20px; margin-bottom: 16px; }
    .footer { background: #1A1A2E; color: #B0B0C0; padding: 48px 0 24px; }
    .footer-grid { display: grid; grid-template-columns: 1.5fr 1fr 1.5fr; gap: 32px; margin-bottom: 36px; }
    .footer-logo { height: 24px; margin-bottom: 10px; filter: brightness(0) invert(1); }
    .footer-text { font-size: 13px; }
    .footer h4 { color: var(--branco); font-size: 14px; margin-bottom: 12px; }
    .footer a { display: block; color: #B0B0C0; text-decoration: none; font-size: 13px; margin-bottom: 6px; }
    .footer a:hover { color: var(--branco); }
    .footer p { font-size: 13px; margin-bottom: 8px; }
    .footer-bottom { border-top: 1px solid #2A2A40; padding-top: 20px; text-align: center; font-size: 12px; }
    @media (max-width: 768px) {
      .nav { display: none; }
      .hero h1 { font-size: 26px; }
      .form-row { grid-template-columns: 1fr; }
      .footer-grid { grid-template-columns: 1fr; gap: 24px; }
      .cards { grid-template-columns: 1fr; }
      .privacy-content { padding: 24px; }
    }
  </style>
</head>
<body>
  <header class="header">
    <div class="container header-inner">
      <div class="logo-area">
        <img src="data:image/png;base64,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" alt="QuintoAndar" class="logo">
      </div>
      <nav class="nav">
        <a href="#atendimento">Atendimento</a>
        <a href="#sac">SAC</a>
        <a href="#ouvidoria">Ouvidoria</a>
        <a href="#contato">Contato</a>
        <a href="#privacidade">Privacidade</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="container">
      <h1>Portal de Suporte QuintoAndar</h1>
      <p class="hero-subtitle">Central de atendimento, SAC, Ouvidoria e canais oficiais de suporte</p>
      <div class="hero-badges">
        <span class="badge">SAC QuintoAndar</span>
        <span class="badge">Atendimento</span>
        <span class="badge">Ouvidoria</span>
        <span class="badge">Suporte</span>
      </div>
    </div>
  </section>

  <section id="atendimento" class="section">
    <div class="container">
      <h2>Canais de Atendimento</h2>
      <p class="section-desc">Escolha o canal mais adequado para o seu atendimento.</p>
      <div class="cards">
        <div class="card">
          <div class="card-icon">📞</div>
          <h3>Telefone QuintoAndar</h3>
          <p>Fale diretamente com a central de atendimento.</p>
          <a href="tel:1140201955" class="btn">Ligar agora</a>
        </div>
        <div class="card">
          <div class="card-icon">💬</div>
          <h3>WhatsApp QuintoAndar</h3>
          <p>Atendimento rápido pelo WhatsApp.</p>
          <a href="https://wa.me/551140201955" class="btn btn-whatsapp" target="_blank" rel="noopener">Abrir WhatsApp</a>
        </div>
        <div class="card">
          <div class="card-icon">🎧</div>
          <h3>Central de Atendimento</h3>
          <p>Suporte para inquilinos, proprietários e dúvidas gerais.</p>
          <a href="#contato" class="btn">Ver opções</a>
        </div>
        <div class="card">
          <div class="card-icon">📧</div>
          <h3>Contato QuintoAndar</h3>
          <p>Envie sua solicitação por e-mail ou formulário.</p>
          <a href="#contato" class="btn">Entrar em contato</a>
        </div>
      </div>
    </div>
  </section>

  <section id="sac" class="section section-alt">
    <div class="container">
      <h2>SAC QuintoAndar</h2>
      <p class="section-desc">Serviço de Atendimento ao Consumidor para reclamações, dúvidas e solicitações.</p>
      <div class="info-box">
        <h3>Como funciona o SAC</h3>
        <ul>
          <li>Atendimento para questões relacionadas a contratos de aluguel e compra</li>
          <li>Acompanhamento de solicitações já abertas</li>
          <li>Esclarecimentos sobre pagamentos, reajustes e rescisões</li>
          <li>Orientação sobre o uso da plataforma QuintoAndar</li>
        </ul>
        <p class="note">O SAC é operado pela QuintoAndar. Este portal realiza a divulgação e o encaminhamento dos interessados.</p>
      </div>
    </div>
  </section>

  <section id="ouvidoria" class="section">
    <div class="container">
      <h2>Ouvidoria QuintoAndar</h2>
      <p class="section-desc">Canal formal para reclamações que não foram resolvidas pelos canais regulares de atendimento.</p>
      <div class="info-box">
        <h3>Quando acionar a Ouvidoria</h3>
        <ul>
          <li>Quando a solicitação não foi resolvida pelo SAC</li>
          <li>Para registrar reclamações formais</li>
          <li>Para acompanhar o andamento de processos já abertos</li>
        </ul>
        <a href="#contato" class="btn">Encaminhar para Ouvidoria</a>
      </div>
    </div>
  </section>

  <section id="contato" class="section section-alt">
    <div class="container">
      <h2>Fale Conosco</h2>
      <p class="section-desc">Preencha o formulário abaixo. Sua solicitação será encaminhada aos canais oficiais da QuintoAndar.</p>
      <form class="contact-form" id="contactForm">
        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome completo</label>
            <input type="text" id="nome" name="nome" required placeholder="Seu nome">
          </div>
          <div class="form-group">
            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" required placeholder="seu@email.com">
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="telefone">Telefone / WhatsApp</label>
            <input type="tel" id="telefone" name="telefone" placeholder="(11) 99999-9999">
          </div>
          <div class="form-group">
            <label for="assunto">Assunto</label>
            <select id="assunto" name="assunto" required>
              <option value="">Selecione</option>
              <option value="sac">SAC / Atendimento</option>
              <option value="ouvidoria">Ouvidoria</option>
              <option value="contrato">Dúvidas sobre contrato</option>
              <option value="pagamento">Pagamentos</option>
              <option value="outro">Outro</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label for="mensagem">Mensagem</label>
          <textarea id="mensagem" name="mensagem" rows="5" required placeholder="Descreva sua solicitação..."></textarea>
        </div>
        <button type="submit" class="btn btn-primary">Enviar solicitação</button>
      </form>
      <div id="formSuccess" class="form-success" style="display:none;">
        <p>✅ Solicitação registrada. Em breve você receberá retorno pelos canais oficiais.</p>
      </div>
    </div>
  </section>

  <!-- POLÍTICA DE PRIVACIDADE -->
  <section id="privacidade" class="privacy">
    <div class="container">
      <div class="privacy-content">
        <h2>Política de Privacidade</h2>
        <p class="update">Última atualização: 11 de dezembro de 2026</p>

        <p>Esta Política de Privacidade descreve como a <strong>G5 Sociedade de Crédito Direto S.A.</strong> (G5Pay), CNPJ nº 51.212.088/0001-46, com sede na Rua Getúlio Vargas, nº 2729, Sala 08, Centro, São José/SC, CEP 88.103-400, trata os dados pessoais coletados por meio deste Portal de Suporte, em conformidade com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018 – LGPD).</p>

        <h3>1. Quem somos</h3>
        <p>Este portal é operado pela G5 Sociedade de Crédito Direto S.A. na qualidade de <strong>parceira comercial independente</strong>, responsável pela divulgação e indicação de interessados nos serviços da <strong>GRPQA LTDA.</strong> (QuintoAndar), CNPJ nº 16.788.643/0001-81. A G5 não presta os serviços imobiliários do QuintoAndar e não atua como SAC oficial ou ouvidoria da referida empresa.</p>

        <h3>2. Quais dados coletamos</h3>
        <p>Por meio do formulário de contato deste portal, podemos coletar os seguintes dados pessoais:</p>
        <ul>
          <li>Nome completo</li>
          <li>Endereço de e-mail</li>
          <li>Número de telefone / WhatsApp</li>
          <li>Assunto da solicitação</li>
          <li>Conteúdo da mensagem enviada</li>
        </ul>
        <p>Não coletamos dados sensíveis (origem racial ou étnica, convicção religiosa, opinião política, saúde, vida sexual, dados genéticos ou biométricos) por meio deste portal.</p>

        <h3>3. Finalidade do tratamento</h3>
        <p>Os dados pessoais são coletados e tratados para as seguintes finalidades:</p>
        <ul>
          <li>Receber e registrar solicitações de atendimento, SAC ou Ouvidoria</li>
          <li>Encaminhar as solicitações aos canais oficiais da QuintoAndar</li>
          <li>Entrar em contato com o titular para esclarecimentos sobre a solicitação</li>
          <li>Cumprir obrigações legais e regulatórias aplicáveis</li>
        </ul>

        <h3>4. Base legal</h3>
        <p>O tratamento dos dados pessoais tem como base legal:</p>
        <ul>
          <li>Execução de procedimentos preliminares relacionados a contrato ou solicitação do titular (art. 7º, V, da LGPD)</li>
          <li>Legítimo interesse da G5 em viabilizar o encaminhamento de solicitações (art. 7º, IX, da LGPD)</li>
          <li>Cumprimento de obrigação legal ou regulatória (art. 7º, II, da LGPD), quando aplicável</li>
        </ul>

        <h3>5. Compartilhamento de dados</h3>
        <p>Os dados fornecidos por meio deste portal poderão ser compartilhados com:</p>
        <ul>
          <li><strong>GRPQA LTDA. (QuintoAndar)</strong>, exclusivamente para fins de encaminhamento e atendimento da solicitação do titular</li>
          <li>Autoridades públicas, quando houver obrigação legal ou determinação judicial</li>
        </ul>
        <p>Não vendemos, alugamos ou comercializamos dados pessoais a terceiros.</p>

        <h3>6. Armazenamento e retenção</h3>
        <p>Os dados serão armazenados pelo tempo necessário para o cumprimento das finalidades descritas nesta Política, ou pelo prazo exigido por lei. Após esse período, os dados serão eliminados ou anonimizados, salvo se houver outra base legal que justifique a retenção.</p>

        <h3>7. Segurança dos dados</h3>
        <p>Adotamos medidas técnicas e administrativas razoáveis para proteger os dados pessoais contra acessos não autorizados, perda, alteração ou divulgação indevida. No entanto, nenhum sistema é completamente seguro, e não podemos garantir segurança absoluta.</p>

        <h3>8. Direitos do titular</h3>
        <p>Nos termos da LGPD, o titular dos dados tem direito a:</p>
        <ul>
          <li>Confirmar a existência de tratamento</li>
          <li>Acessar seus dados</li>
          <li>Corrigir dados incompletos, inexatos ou desatualizados</li>
          <li>Solicitar a anonimização, bloqueio ou eliminação de dados desnecessários ou excessivos</li>
          <li>Solicitar a portabilidade dos dados</li>
          <li>Revogar o consentimento, quando o tratamento for baseado nele</li>
          <li>Obter informações sobre o compartilhamento de seus dados</li>
        </ul>
        <p>Para exercer seus direitos, entre em contato pelo formulário deste portal ou pelo e-mail: <strong>contato@g5pay.com.br</strong>.</p>

        <h3>9. Cookies e tecnologias de rastreamento</h3>
        <p>Este portal, em sua versão atual, não utiliza cookies de rastreamento, análise de comportamento ou publicidade. Caso passemos a utilizar cookies no futuro, esta Política será atualizada e os usuários serão informados.</p>

        <h3>10. Alterações nesta Política</h3>
        <p>Esta Política de Privacidade poderá ser atualizada a qualquer momento. A versão mais recente estará sempre disponível neste portal, com indicação da data da última atualização.</p>

        <h3>11. Contato do Encarregado (DPO)</h3>
        <p>Para questões relacionadas à proteção de dados pessoais, o titular pode entrar em contato com a G5 Sociedade de Crédito Direto S.A. pelo e-mail <strong>contato@g5pay.com.br</strong> ou pelo telefone <strong>(48) 3199-2075</strong>.</p>

        <h3>12. Foro</h3>
        <p>Qualquer controvérsia decorrente desta Política será resolvida no foro da comarca de São José/SC, com renúncia a qualquer outro, por mais privilegiado que seja.</p>
      </div>
    </div>
  </section>

  <section class="disclaimer">
    <div class="container">
      <h3>Informação importante sobre este portal</h3>
      <p>
        Este portal é operado pela <strong>G5 Sociedade de Crédito Direto S.A.</strong> (G5Pay – CNPJ 51.212.088/0001-46) 
        na qualidade de <strong>parceira comercial independente</strong> responsável pela divulgação e indicação de interessados 
        nos serviços da <strong>GRPQA LTDA.</strong> (QuintoAndar – CNPJ 16.788.643/0001-81).
      </p>
      <p>
        A G5 <strong>não é</strong> a prestadora dos serviços imobiliários do QuintoAndar, não se apresenta como 
        departamento interno, SAC oficial ou ouvidoria da QuintoAndar, e não celebra contratos em nome da GRPQA LTDA. 
        O atendimento final, análises, contratações e execução dos serviços são de responsabilidade exclusiva da QuintoAndar.
      </p>
      <p>
        O uso da marca QuintoAndar, das expressões SAC, Central de Atendimento, Ouvidoria e dos canais de suporte 
        neste portal está autorizado conforme Instrumento de Autorização Comercial firmado entre as partes.
      </p>
    </div>
  </section>

  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <img src="data:image/png;base64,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" alt="QuintoAndar" class="footer-logo">
          <p class="footer-text">Portal de Suporte autorizado</p>
        </div>
        <div>
          <h4>Canais</h4>
          <a href="#sac">SAC QuintoAndar</a>
          <a href="#ouvidoria">Ouvidoria</a>
          <a href="#atendimento">Atendimento</a>
          <a href="#contato">Contato</a>
          <a href="#privacidade">Política de Privacidade</a>
        </div>
        <div>
          <h4>Empresas</h4>
          <p>Anunciante: G5 Sociedade de Crédito Direto S.A.<br>CNPJ 51.212.088/0001-46</p>
          <p>Empresa anunciada: GRPQA LTDA. (QuintoAndar)<br>CNPJ 16.788.643/0001-81</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>© 2026 Portal de Suporte — Divulgação autorizada. Todos os direitos das marcas pertencem aos respectivos titulares.</p>
      </div>
    </div>
  </footer>

  <script>
    document.addEventListener('DOMContentLoaded', function () {
      const form = document.getElementById('contactForm');
      const success = document.getElementById('formSuccess');
      if (form) {
        form.addEventListener('submit', function (e) {
          e.preventDefault();
          form.style.display = 'none';
          success.style.display = 'block';
        });
      }
    });
  </script>
</body>
</html>

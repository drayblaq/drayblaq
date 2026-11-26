<div align="center">

<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=venom&color=0:050a16,50:0a2a52,100:1f6fb5&height=240&section=header&text=Alabi%20Damilare&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Support%20technique%20%C2%B7%20DevOps%20%C2%B7%20D%C3%A9veloppement%20web&descSize=20&descAlignY=60" width="100%" alt="Alabi Damilare" />

<!-- Typing animation -->
<a href="https://dray-s-portfolio.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=720&height=40&lines=%24+whoami+%E2%86%92+%C3%89tudiant+en+Master+informatique+%40+Epitech+Paris;%24+cat+objectif.txt+%E2%86%92+Stage%2C+alternance+ou+emploi+%C3%A0+temps+partiel;%24+docker+compose+up+%E2%86%92+CI%2FCD%2C+Docker+Swarm%2C+Google+Cloud;%24+echo+%24DISPONIBILIT%C3%89+%E2%86%92+imm%C3%A9diatement" alt="Typing animation" />
</a>

<br/>

<p>
  <a href="https://dray-s-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-1F6FB5?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:damilare.alabi.dev@gmail.com"><img src="https://img.shields.io/badge/Email-0B2A4A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Epitech-PGE4-000000?style=for-the-badge" alt="Epitech" />
  <img src="https://img.shields.io/badge/Disponible-imm%C3%A9diatement-2EA44F?style=for-the-badge" alt="Disponible" />
  <img src="https://komarev.com/ghpvc/?username=drayblaq&label=Visites&color=1f6fb5&style=for-the-badge" alt="Visites" />
</p>

</div>

## Ce que je cherche

Un **stage, une alternance ou un emploi à temps partiel** en **support technique**, **DevOps** ou **développement web**, en Île-de-France.

## Ce que je sais faire

| Domaine | Compétences |
|---|---|
| **Support IT** | Support utilisateurs, dépannage Wi-Fi et Ethernet, postes Windows, câblage |
| **DevOps et Cloud** | Docker, Docker Compose, Docker Swarm, GitLab CI, Azure Pipelines, Google Cloud (VM), Linux |
| **Développement web** | Next.js, React, TypeScript, Tailwind CSS, Supabase (avec outils d'IA) |
| **En cours d'apprentissage** | Kubernetes, Excel |

<p align="center">
  <img src="https://skillicons.dev/icons?i=docker,gitlab,github,azure,gcp,linux,nginx,git,nextjs,react,ts,tailwind,supabase,postgres,flutter,elixir,vercel&perline=9" alt="Stack" />
</p>

## Projets

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Trinity DevOps</h3>
      <sub>Oct. - nov. 2026 · équipe de 3</sub>
      <p>Chaîne CI/CD complète : scan de secrets, tests, images Docker, déploiement automatique sur Docker Swarm avec retour arrière.</p>
      <p><img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white" /> <img src="https://img.shields.io/badge/Docker%20Swarm-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /></p>
    </td>
    <td width="33%" valign="top">
      <h3>Time Manager</h3>
      <sub>Sept. - oct. 2026 · équipe de 3</sub>
      <p>Application de pointage (API Elixir/Phoenix, web, mobile). J'ai géré le déploiement : Docker Compose et pipeline Azure.</p>
      <p><img src="https://img.shields.io/badge/Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white" /> <img src="https://img.shields.io/badge/Azure%20Pipelines-0078D4?style=flat-square&logo=azuredevops&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /></p>
    </td>
    <td width="33%" valign="top">
      <h3>Ébène</h3>
      <sub>Juil. - sept. 2026</sub>
      <p>Boutique en ligne bilingue utilisée par la marque : ses clients commandent via le site.</p>
      <p><img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" /></p>
      <a href="https://xwebene.shop">Voir le site</a>
    </td>
  </tr>
</table>

<details>
<summary><b>Comment fonctionne ma chaîne CI/CD (Trinity DevOps)</b></summary>

```mermaid
flowchart LR
  A([Push sur develop ou main]) --> B[Scan de secrets<br/>gitleaks]
  B --> C[Tests<br/>Jest et Vitest]
  C --> D[Build des images Docker]
  D --> E{Branche ?}
  E -->|develop| F[Déploiement dev<br/>port 8081]
  E -->|main| G[Déploiement prod<br/>port 80]
  F --> H([Smoke test])
  G --> H
  H -.->|échec| I[Retour arrière automatique]
```

</details>

---

<p align="center">
  <a href="https://dray-s-portfolio.vercel.app">Portfolio</a> ·
  <a href="mailto:damilare.alabi.dev@gmail.com">damilare.alabi.dev@gmail.com</a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0b2a4a,100:1f6fb5&height=90&section=footer" alt="" />

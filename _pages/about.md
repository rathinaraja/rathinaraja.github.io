---
layout: about
title: Home
permalink: /
subtitle: '<span style="color:#6A1B9A;">Researcher, Stanford University, Palo Alto, USA</span>'

profile:
  align: right
  image: prof_pic.jpeg
  image_circular: false # crops the image to make it circular
  more_info: > 
    <p style="font-size: 0.75em; font-style: italic;">
      Look at everything as an infant does; absorbing everything, not judging anything, not labelling anyone!!!
    </p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 3 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am an AI/ML researcher with over 10 years of combined research and technical experience across machine learning, distributed computing, computer vision, and biomedical AI. I hold a Ph.D. in Information and have conducted postdoctoral research in South Korea and the United States, most recently at Stanford University School of Medicine. 

My work focuses on developing end-to-end AI systems, from data preparation and representation learning to model training, evaluation, and deployment. My expertise includes Generative AI, Agentic AI, Large Language Models (LLMs), Computer Vision, Multimodal AI, and Scalable ML Systems. I have developed applications involving retrieval-augmented generation (RAG), LLM-based tool orchestration, image classification, object detection, anomaly detection, segmentation, and predictive modeling.

At Stanford, my research focused on computational pathology and cancer-related AI, including whole-slide image analysis, tissue classification, multimodal learning, and survival prediction. I have also worked on distributed computing, resource optimization, graph representation learning, environmental forecasting, and industrial defect detection. I am particularly interested in building AI systems that are reliable, computationally efficient, reproducible, and useful in practice. My work emphasizes data quality, careful model evaluation, interpretability, and translating research methods into working applications.

My research has been published at NeurIPS, MICCAI, CVPR, and journals including ACM Computing Surveys, Expert Systems with Applications, IEEE Access, and Engineering Applications of Artificial Intelligence. My research philosophy is simple: build reliable data, develop generalizable models, and deliver interpretable, reproducible, and practically useful AI systems.

I am open to research collaborations and opportunities involving applied AI/ML, agentic AI, intelligent software systems, and biomedical applications.

<style>
/* Profile portrait: comfortable desktop sizing and a phone-friendly stacked layout. */
.profile {
  width: clamp(235px, 23%, 320px) !important;
  max-width: 100%;
  margin-left: 1.6rem;
  margin-bottom: 1.2rem;
}
.profile img,
.profile .img-fluid {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  border-radius: 12px;
}
.profile .more-info,
.profile .more-info p {
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  overflow-wrap: break-word;
  word-break: normal;
  line-height: 1.55;
}
.profile .more-info p {
  font-size: calc(.86rem - 1pt) !important;
  text-align: center;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  margin: 0 !important;
  padding: 0 !important;
}
@media (max-width: 767px) {
  .profile,
  .profile.float-right,
  .profile.float-left {
    float: none !important;
    width: min(100%, 280px) !important;
    max-width: 100% !important;
    margin: 0 auto 1.7rem !important;
    padding: 0 !important;
  }
  .profile img,
  .profile .img-fluid {
    width: 100% !important;
    max-width: 280px;
    height: auto !important;
    margin: 0 auto;
  }
  .profile .more-info,
  .profile .more-info p {
    width: 100%;
    max-width: 280px;
    margin-left: auto;
    margin-right: auto;
  }
}
/* Make the portrait and its quotation one flush, equal-width column on desktop and mobile. */
.profile {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
}
.profile picture,
.profile figure,
.profile .profile-image,
.profile .more-info {
  display: block;
  width: 100% !important;
  max-width: 100% !important;
  min-width: 0;
  box-sizing: border-box;
  margin: 0 !important;
  padding: 0 !important;
}
.profile picture img,
.profile figure img,
.profile > img,
.profile .img-fluid {
  display: block !important;
  width: 100% !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}
.profile .more-info {
  margin-top: 0.3rem !important;
  text-align: center !important;
  line-height: 1.4;
}
.profile .more-info > :first-child,
.profile .more-info p {
  margin-top: 0 !important;
  padding-top: 0 !important;
  text-align: center !important;
}
</style>

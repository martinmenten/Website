+++
title = "Masked position modeling as a pre-training strategy for foundational deformable image registration models"
date = 2026-10-01T00:00:00

# Authors. Comma separated list, e.g. `["Bob Smith", "David Jones"]`.
authors = ["W Karbole", "V Sideri-Lampretsa", "H Qiu", "J Suk", "D Mildenberger", "J Brandt", "VA Zimmer", "HPN Scholl", "U Schmidt-Erfurth", "S Sacu", "H Bogunović", "S Sivaprasad", "AJ Lotery", "D Rueckert", "MJ Menten"]

# Publication type.
# Legend:
# 0 = Uncategorized
# 1 = Conference paper
# 2 = Journal article
# 3 = Manuscript
# 4 = Report
# 5 = Book
# 6 = Book section
publication_types = ["2"]

# Publication name and optional abbreviated version.
publication = "In *IEEE Transactions on Medical Imaging*"
publication_short = ""

# Abstract.
abstract = "The core objective of deformable image registration (DIR), estimating a displacement vector field that aligns two images, is fundamentally the same across imaging modalities and anatomical regions. Although this shared objective should imply the use of foundation models, most deep learning approaches for DIR operate within narrow domain-specific settings. Vision Transformers (ViTs) are the predominant choice for foundation models in many image processing tasks due to their excellent generalization capabilities and robustness to domain shifts. However, their use remains largely underexplored for DIR, which we attribute to a lack of suitable pre-training schemes. To address this need, we introduce MPM-Reg, a transferable, modality-agnostic training paradigm based on masked position modeling (MPM), enabling the use of fully transformer-based models as foundation models for image registration. Unlike conventional masked data modeling, which predicts the content of masked image patches, MPM masks the positional information and predicts the spatial relationship between image patches. Initially, we employ MPM on single images, which naturally aligns self-supervised pre-training of ViTs with the downstream registration task. Subsequently, we extend MPM to predict the positions of target patches within source images, re-formulating DIR through the lens of MPM. Experiments across eleven diverse datasets demonstrate MPM-Reg's competitive performance compared to state-of-the-art baselines. Crucially, MPM-Reg benefits from heterogeneous multi-domain data, which degrades the performance of existing methods, paving the way for scalable foundation models for DIR."

# Summary. An optional shortened abstract.
summary = "*IEEE Transactions on Medical Imaging, 2026*"

# Digital Object Identifier (DOI)
doi = "10.1109/TMI.2026.3747021"

# Is this a featured publication? (true/false)
featured = true

# Tags (optional).
#   Set `tags = []` for no tags, or use the form `tags = ["A Tag", "Another Tag"]` for one or more tags.
tags = []

# Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["deep-learning"]` references 
#   `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects = []

# Slides (optional).
#   Associate this page with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references 
#   `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides = ""

# Links (optional).
url_pdf = "/files/MPMReg.pdf"
url_preprint = ""
url_code = ""
url_dataset = ""
url_project = ""
url_slides = ""
url_video = ""
url_poster = ""
url_source = ""

# Custom links (optional).
#   Uncomment line below to enable. For multiple links, use the form `[{...}, {...}, {...}]`.
# links = [{name = "Custom Link", url = "http://example.org"}]

# Does this page contain LaTeX math? (true/false)
math = true

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
[image]
  # Caption (optional)
  caption = ""

  # Focal point (optional)
  # Options: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight
  focal_point = ""
+++
&nbsp;
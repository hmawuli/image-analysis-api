app/
├── main.py             # FastAPI application
├── routes/
│   ├── upload.py       # Image upload endpoint
│   └── analyze.py      # Image analysis endpoint
├── services/
│   ├── storage_service.py  # Image storage & retrieval
│   └── analysis_service.py # Mock analysis logic
├── utils/
│   ├── validators.py       # File validation logic
│   └── id_generator.py     # Unique image ID generator
└── uploads/            # Folder for storing uploaded images
venv/                   # Python virtual environment
# image-analysis-api

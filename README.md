# Dynaweps

Dynamically generated widgets for webpage editing with natural language
and direct element selection. Code for the paper "Dynaweps: Dynamically
Generated Widgets for Webpage Editing with NLP and Element Selection"
(Journal on Interactive Systems, 2026).

Demo video: https://www.youtube.com/watch?v=UP8AqhmQzcE&t=75s

## Requirements
- Node.js v20.11.1
- A DeepSeek API key (create your own on the DeepSeek platform)
- DeepSeek model: deepseek-chat (accessed June 2026)

## Structure
The application runs from the backend. The React client lives inside the
backend folder, and the backend serves its built version.

## Installation and run
1. Clone the repository.
2. In the backend folder, run `npm install`.
3. Create a `.env` file in the backend folder containing your own key
   (never commit this file): `DEEPSEEK_API_KEY=your_key_here`
4. Start the application with `npm start` and open the address printed
   in the terminal.

## Modifying the client (optional)
If you change the frontend code, go to the client folder and run
`npm run build`. Then restart the backend with `npm start`.

## Where to find things
- DeepSeek prompt and JSON schema: `deepseekServices.js`
- Study materials (tasks, example webpages, CSS test, questionnaire): `study/`
- Anonymized participant data (P1 to P9): `data/`

## License
[MIT]

## Citation
If you use this code or data, please cite the archived release:

Bahizire, I., Zheng, Q., and Li, Z. (2026). Dynaweps (v1.0-jis-submission)
[Software and data]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

Accompanying paper (submitted to the Journal on Interactive Systems):

Bahizire, I., Zheng, Q., and Li, Z. Dynaweps: Dynamically Generated
Widgets for Webpage Editing with NLP and Element Selection.

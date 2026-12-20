खड्डा! — Android-ready web prototype v0.1

काय काम करते:
- डेमो खड्डा बटणाने धक्का animation व count
- DeviceMotion/accelerometer event listener (supported browser/device मध्ये)
- प्रवास timer, impact log, report share/copy
- पूर्णपणे client-side; account/server/API लागत नाही

Android वर वापरणे:
1. फोल्डरमधील index.html आणि manifest.json एका static hosting वर मोफत publish करा (उदा. GitHub Pages).
2. Android Chrome मध्ये ती URL उघडा.
3. Chrome मेनूमधून "Add to Home screen" निवडा.
4. Motion permission विचारल्यास परवानगी द्या. iPhone Safari प्रमाणे काही browser मध्ये user gesture नंतरच permission मिळते.

महत्त्वाच्या मर्यादा:
- हा पहिला prototype आहे, signed APK नाही.
- accelerometer threshold हा फक्त अचानक हालचाल ओळखण्याचा heuristic आहे. खड्डा, रस्ता, बाईकची suspension किंवा मणक्याची इजा यांचे निदान करत नाही.
- फोन सुरक्षितरीत्या माउंट केलेला असावा. वाहन चालवताना स्क्रीन पाहू नये.
- पुढील टप्प्यात Android APK (Capacitor/Android Studio), calibration, ride session आणि अधिक चांगली animation करता येईल.

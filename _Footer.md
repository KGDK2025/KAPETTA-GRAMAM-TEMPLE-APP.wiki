
import React, { useState, useEffect } from 'react';

const Footer: React.FC = () => {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [appQrCodeUrl, setAppQrCodeUrl] = useState<string>('');
  const [isHosted, setIsHosted] = useState(false);
  const [appUrl, setAppUrl] = useState('');

  useEffect(() => {
    if (typeof window !== 'undefined') {
        const protocol = window.location.protocol;
        const hostname = window.location.hostname;
        // An app is considered "hosted" if it's served over http/https and not from localhost or a local IP.
        // The file protocol indicates it's running locally from the filesystem.
        if ((protocol === 'https:' || protocol === 'http:') && hostname !== 'localhost' && hostname !== '127.0.0.1' && hostname !== '0.0.0.0') {
            setIsHosted(true);
            // Use origin and pathname to build a full URL that can be shared
            setAppUrl(window.location.origin + window.location.pathname);
        } else {
            setIsHosted(false);
        }
    }
  }, []);


  useEffect(() => {
    // Generate QR Code URL only when modal is opened, and if the app is hosted.
    if (isHosted && isModalOpen && !appQrCodeUrl && appUrl) {
      const qrUrl = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(appUrl)}`;
      setAppQrCodeUrl(qrUrl);
    }
  }, [isModalOpen, appQrCodeUrl, isHosted, appUrl]);

  return (
    <>
      <footer className="bg-orange-700 text-orange-100 py-6 text-center">
        <div className="container mx-auto px-4">
          <div className="mb-4">
            <button
              onClick={() => setIsModalOpen(true)}
              className="bg-white text-orange-700 font-semibold py-2 px-5 rounded-lg shadow-md hover:bg-orange-100 transition duration-300"
              aria-label="Share App (ആപ്പ് പങ്കുവെക്കുക)"
            >
              Share App (ആപ്പ് പങ്കുവെക്കുക)
            </button>
          </div>
          <p className="text-sm">
            &copy; {new Date().getFullYear()} Kalpetta Gramamn Devi Karumakan Temple. All Rights Reserved.
          </p>
          <p className="text-xs mt-2">
            App Template by AI. (ഈ ടെംപ്ലേറ്റ് AI നിർമ്മിതമാണ്)
          </p>
        </div>
      </footer>

      {isModalOpen && (
        <div 
          className="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center z-50 p-4"
          onClick={() => setIsModalOpen(false)}
          role="dialog"
          aria-modal="true"
          aria-labelledby="share-modal-title"
        >
          <div 
            className="bg-white rounded-lg shadow-xl p-6 md:p-8 max-w-md w-full text-center text-gray-800"
            onClick={(e) => e.stopPropagation()} // Prevent closing when clicking inside modal
          >
            <h3 id="share-modal-title" className="text-2xl font-bold text-orange-700 mb-4">Share App (ആപ്പ് പങ്കുവെക്കുക)</h3>
            
            {isHosted ? (
                <>
                    <p className="text-gray-600 mb-5">
                      ഈ QR കോഡ് സ്കാൻ ചെയ്താൽ ഈ ആപ്ലിക്കേഷൻ മറ്റുള്ളവരുടെ ഫോണിൽ തുറക്കാൻ സാധിക്കും.
                      (Scanning this QR code will open this application on others' phones.)
                    </p>
                    <div className="flex justify-center">
                      {appQrCodeUrl ? (
                        <div className="inline-block p-2 border border-gray-300 rounded-md bg-white">
                          <img 
                            src={appQrCodeUrl} 
                            alt="App QR Code (ആപ്പ് QR കോഡ്)" 
                            className="w-48 h-48"
                          />
                        </div>
                      ) : (
                        <div className="w-48 h-48 bg-gray-200 flex items-center justify-center rounded-md">
                          <p className="text-sm text-gray-500">Loading QR...</p>
                        </div>
                      )}
                    </div>
                </>
            ) : (
                <div className="text-left bg-yellow-50 border-l-4 border-yellow-400 p-4 rounded-md">
                    <h4 className="font-bold text-yellow-800">പങ്കിടാൻ സാധ്യമല്ല (Sharing Not Possible)</h4>
                    <p className="text-yellow-700 mt-2 text-sm">
                        ഈ ആപ്ലിക്കേഷൻ നിലവിൽ നിങ്ങളുടെ ഉപകരണത്തിൽ മാത്രമാണ് പ്രവർത്തിക്കുന്നത്, അതിനാൽ ഇതിന് പങ്കുവെക്കാൻ കഴിയുന്ന ഒരു പബ്ലിക് ലിങ്ക് ഇല്ല.
                        <br/><br/>
                        (This application is currently running only on your device, so it doesn't have a public link that can be shared.)
                    </p>
                    <p className="text-yellow-700 mt-3 text-sm">
                        മറ്റുള്ളവരുമായി പങ്കുവെക്കുന്നതിന്, നിങ്ങൾ ഇത് ഇൻ്റർനെറ്റിൽ ഹോസ്റ്റ് ചെയ്യേണ്ടതുണ്ട്. <strong>GitHub Pages</strong> ഉപയോഗിച്ച് ഇത് സൗജന്യമായി ചെയ്യാൻ സാധിക്കും. ഹോസ്റ്റ് ചെയ്തുകഴിഞ്ഞാൽ, ഈ QR കോഡ് സ്വയമേവ പ്രവർത്തിക്കും.
                        <br/><br/>
                        (To share it with others, you need to host it on the internet. You can do this for free using <strong>GitHub Pages</strong>. Once hosted, this QR code feature will work automatically.)
                    </p>
                </div>
            )}
            
            <button 
              onClick={() => setIsModalOpen(false)}
              className="mt-6 bg-orange-600 hover:bg-orange-700 text-white font-semibold py-2 px-6 rounded-md shadow-sm w-full"
            >
              Close (അടയ്ക്കുക)
            </button>
          </div>
        </div>
      )}
    </>
  );
};

export default Footer;
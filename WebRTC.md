Welcome to the WebRTC wiki!
# WebRTC Implementation in linux TV Platform
   Recently, I was required to provide the schedule for **WebRTC Implementation**, and I am really interested in this standardization and decided to learn it with [chromium open source](https://cs.chromium.org/search).
   And also there is link for deep learning about WebRTC([WebRTC Org](https://webrtc.org/)), it includes all kinds of information about WebRTC. As I mentioned previously, this page is only for my WebRTC study, and it may contain some mistakes or misunderstandings, any correction or suggest is highly appreciated.
    Now, let me get started.


## Description for WebRTC

    
  WebRTC is Web Real Time Communications which is recommended by W3C standard,it's open and free for everyone. Chromium, Opera and Firefox browsers have supported this standard for a long time. Today, especially with the Internet, a lot of fantastic web real time communication applications are based on this standard. It's an important milestone on the process of HTML5 that combines audio, video and network.


## Main Feature for WebRTC
   The items below are some basic understanding for WebRTC, if you are familiar with some live streaming, I think it's easy to understand.
* Audio/Video Input and Output
* Network Connection



   This is the most interesting module I think. The communication between participants are using RTCPeerConnection.
For example:(the different thing is there is not a transfer server for WebRTC, it's p-2-p)
 
1. build a local communication phone:  local phone = localConnection = new RTCPeerConnction
2. established the communication line: phone line = sendChannel = localConnection.createDataChannel
3. generate local communication descriptor: the phone number after the connection done = localConnection.createOffer(), get Description
4. told your private friend your number:  remoteConnection(your friend's phone number =).setRemoteDescription(Description)
5. your friend told his/her phone nymber: remoteConnection.createAnswer() ==> Description, 
6. your friend build his number:  remoteConnection.setLocalDescription(desc)(this is little confusing, I'll explain it later)
7. I got the friend's feedback:  localConnection.onicecandidate
8. the communication line is done
9. I send a message to my friend: sendChannel.send(message)
10. my friend received message: remoteConnection.ondatachannel(message); 


   
* Audio/Video Capture, Encode and Transport
* Audio/Video Receive, Decode and Display


## sample:
` if (navigator.mozGetUserMedia) {
      result.browser = 'firefox';
      result.version = this.extractVersion(navigator.userAgent,
          /Firefox\/(\d+)\./, 1);
    } else if (**navigator.webkitGetUserMedia**) {
      // Chrome, Chromium, Webview, Opera, all use the chrome shim for now
      if (window.webkitRTCPeerConnection) {
        result.browser = 'chrome';
        result.version = this.extractVersion(navigator.userAgent,
          /Chrom(e|ium)\/(\d+)\./, 2);
      } else { // Safari (in an unpublished version) or unknown webkit-based.
        if (navigator.userAgent.match(/Version\/(\d+).(\d+)/)) {
          result.browser = 'safari';
          result.version = this.extractVersion(navigator.userAgent,
            /AppleWebKit\/(\d+)\./, 1);
        } else { // unknown webkit-based browser.
          result.browser = 'Unsupported webkit-based browser ' +
              'with GUM support but no WebRTC support.';
          return result;
        }
      }
    } else if (navigator.mediaDevices &&
        navigator.userAgent.match(/Edge\/(\d+).(\d+)$/)) { // Edge.
      result.browser = 'edge';
      result.version = this.extractVersion(navigator.userAgent,
          /Edge\/(\d+).(\d+)$/, 2);
    } else if (navigator.mediaDevices &&
        navigator.userAgent.match(/AppleWebKit\/(\d+)\./)) {
        // Safari, with webkitGetUserMedia removed.
      result.browser = 'safari';
      result.version = this.extractVersion(navigator.userAgent,
          /AppleWebKit\/(\d+)\./, 1);
    } else { // Default fallthrough: not supported.
      result.browser = 'Not a supported browser.';
      return result;
    }`





   

   
  




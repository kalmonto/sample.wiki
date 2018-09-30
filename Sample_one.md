//
//  FileViewController.swift
//  SampleTest
//

import UIKit
import AWSS3
import UserNotifications
import AVFoundation

class CustomTableViewCell: UITableViewCell {
    
    @IBOutlet weak var cardView_util: UIView!
    @IBOutlet weak var file_iconImg_util: UIImageView!
    @IBOutlet weak var name_label_util: UILabel!
    @IBOutlet weak var size_label_util: UILabel!
    @IBOutlet weak var progressview_util: UIProgressView!
    @IBOutlet weak var status_label_util: UILabel!
    @IBOutlet weak var control_button_util: UIButton!
}

struct Item : Codable {
    
    var url : URL
    var title : String
    var exten : String
    var size : String
    
    init(url : URL, title: String, exten : String, size: String) {
        
        self.url = url
        self.title = title
        self.exten = exten
        self.size = size
    }
}

@available(iOS 10.0, *)
@available(iOS 10.0, *)
class FileViewController: UIViewController,UITableViewDataSource,UITableViewDelegate,UIDocumentPickerDelegate,UINavigationControllerDelegate,UNUserNotificationCenterDelegate  {
    
    @IBOutlet weak var tableView_util: UITableView!
    
    // AWSS3 CONFIGURATIONS
    let S3BucketName = "ajustorage"
    private var progressBlock: AWSS3TransferUtilityProgressBlock?
    private var completionHandler: AWSS3TransferUtilityUploadCompletionHandlerBlock?
    private var uploadTask: AWSS3TransferUtilityUploadTask?
    private var status: AWSS3TransferUtilityTransferStatusType?
    
    private lazy var transferUtility: AWSS3TransferUtility = {
        return AWSS3TransferUtility.default()
    }()
    
    let uploadRequest = AWSS3TransferUtilityUploadTask()
    var uploadRequests = Array<AWSS3TransferUtilityUploadTask?>()
    var uploadFileURLs = Array<URL?>()
    var items = [Item]()
    var tableArray = [Item]()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        //requesting for authorization
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge], completionHandler: {didAllow, error in
            
        })
        
        tableView_util.tableFooterView = UIView()

        self.progressBlock = {(task, progress) in
            DispatchQueue.main.async(execute: {
                print("Uploading...")
            })
        }
        
        self.completionHandler = { (task, error) -> Void in
            DispatchQueue.main.async(execute: {
                if let error = error {
                    print("Failed with error: \(error)")
                }else{
                    print("Success")
                }
            })
        }
        
        NotificationCenter.default.addObserver(self, selector: #selector(resumeyourtask(_:)), name: Notification.Name(rawValue: "applicationDidBecomeActive"), object: nil)
        NotificationCenter.default.addObserver(self, selector: #selector(resumeyourtaskbackground(_:)), name: Notification.Name(rawValue: "applicationDidEnterBackground"), object: nil)
        NotificationCenter.default.addObserver(self, selector: #selector(disconnectPaxiSocket(_:)), name: Notification.Name(rawValue: "applicationWillTerminate"), object: nil)
        
        /*if let data = UserDefaults.standard.data(forKey:"items") {
            do {
                let itemsUser = try PropertyListDecoder().decode(Array<Item>.self, from: data)
                print("*************", itemsUser)
                //tableArray.append(contentsOf:itemsUser)
                tableArray = itemsUser
                print("*************", tableArray)
                
            } catch { print(error) }
        }*/
        
        if tableArray.count == 0 {
            self.tableView_util.isHidden = true
        }
    }
    
    
    // MARK - FILE PICK NAV BAR ACTION
    @IBAction func plus_Click(_ sender: Any) {
        let importMenu = UIDocumentPickerViewController(documentTypes: ["public.item, public.text",
                                                                        "com.apple.iwork.pages.pages",
                                                                        "public.data"], in: .import)
        importMenu.delegate = self
        importMenu.modalPresentationStyle = .formSheet
        self.present(importMenu, animated: true) {
            if #available(iOS 11.0, *) {
                importMenu.allowsMultipleSelection = true;
            } else {
                self.present(importMenu, animated: true, completion: nil)
            }
        }
    }
    
    public func documentPicker(_ controller: UIDocumentPickerViewController,didPickDocumentsAt urls: [URL]) {
        
        let newUrls = urls.compactMap { (url: URL) -> URL? in
           
            var tempURL = URL(fileURLWithPath: NSTemporaryDirectory())
            let fileurl: URL = url as URL
            let filename = url.lastPathComponent
            let fileextension = url.pathExtension
            tempURL.appendPathComponent(url.lastPathComponent)
            
            var fileSize : UInt64
            do {
                
                let pathString = fileurl.path
                let attr = try FileManager.default.attributesOfItem(atPath: pathString)
                fileSize = attr[FileAttributeKey.size] as! UInt64
                
                //If you convert to NSDictionary, you can get file size old way as well.
                let dict = attr as NSDictionary
                fileSize = dict.fileSize()
                //print("FILE SIZE********: \(fileSize)")
                
                // Replace with data.count
                let byteCount = fileSize
                let bcf = ByteCountFormatter()
                bcf.allowedUnits = [.useAll]
                bcf.countStyle = .file
                let string = bcf.string(fromByteCount: Int64(byteCount))
                //print("FILE SIZE MBGB********: \(string)")
                print("DATA: \(filename)","URL: \(fileurl)", "NAME: \(filename)", "EXTENSION: \(fileextension)", "SIZE: \(string)")
                
                //let urlString = "\(fileurl)"
                items.append(Item(url: fileurl, title: filename, exten: fileextension, size: string))

                UserDefaults.standard.set(try? PropertyListEncoder().encode(items), forKey:"items")
                UserDefaults.standard.synchronize()
                
                if let data = UserDefaults.standard.data(forKey:"items") {
                    do {
                        let itemsUser = try PropertyListDecoder().decode(Array<Item>.self, from: data)
                        //print("*************", itemsUser)
                        tableArray = itemsUser
                        //print("*************", tableArray)
                    } catch { print(error) }
                }
                
                if tableArray.count != 0 {
                    self.tableView_util.isHidden = false
                    self.tableView_util.reloadData()
                }
                
            } catch {
                print("Error: \(error)")
            }
            return tempURL
        }
    }
    
    func documentPickerWasCancelled(_ controller: UIDocumentPickerViewController) {
        print("view was cancelled")
        dismiss(animated: true, completion: nil)
        if tableArray.count > 0 {
            self.tableView_util.reloadData()
        }
    }
    
    // MARK - TABLE VIEW DELEGATIONS
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return self.tableArray.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        let cell = tableView.dequeueReusableCell(withIdentifier: "cell", for: indexPath) as! CustomTableViewCell
        let item = tableArray[indexPath.row]
        //print(self.tableArray)

        if tableArray.count > 0 {
            cell.name_label_util.text = item.title
            cell.size_label_util.text = item.size
            cell.control_button_util.tag  = indexPath.row
            cell.control_button_util.addTarget(self, action: #selector(playpause), for: .touchUpInside)
            DispatchQueue.main.asyncAfter(deadline: .now() + 1.0, execute: {
                print("Calling.....")
                self.uploadData(indexPath: indexPath, file: item.url, keyname: item.title, exten: item.exten)
                //cell.accessoryType = .checkmark
                //cell.control_button_util.setImage(UIImage(named: "play.png"),  for:.normal)
            })
        }
        return cell
    }
    
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        print("You tapped cell number \(indexPath.row).")
    }
    
    func tableView(_ tableView: UITableView, canEditRowAt indexPath: IndexPath) -> Bool {
        return true
    }
    
    func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCellEditingStyle, forRowAt indexPath: IndexPath) {
        if (editingStyle == UITableViewCellEditingStyle.delete) {
            // delete data and row
            tableArray.remove(at: indexPath.row)
            tableView.deleteRows(at: [indexPath], with: .fade)
        }
    }
    
    // MARK - UPLOAD FILE FUNCTION
    private func uploadData(indexPath : IndexPath, file url: URL, keyname : String, exten: String) {
        
        let bucket = S3BucketName
        let key = keyname
        let contentType = "text/\(exten)"
        let expression = AWSS3TransferUtilityUploadExpression()
        expression.progressBlock = {(task, progress) in DispatchQueue.main.async(execute: {
            
                // Do something e.g. Update a progress bar.
                let cell = self.tableView_util.cellForRow(at: indexPath) as! CustomTableViewCell
                cell.progressview_util.progress = Float(progress.fractionCompleted)
                print("SENT \(Float(progress.completedUnitCount))")
            
                let percentageUploaded:Float = Float(progress.fractionCompleted) * 100
                cell.status_label_util.text! = NSString(format:"Uploading: %.0f%%",percentageUploaded) as String //"\(Float(progress.completedUnitCount))"
                
                // Need to change
                if cell.status_label_util.text == "Uploading: 100%" {
                    cell.status_label_util.text = "File Successfully Uploaded!"
                    //cell.control_button_util.setImage(UIImage(named: "right.png"),  for:.normal)
                    cell.accessoryType = .checkmark
                    cell.control_button_util.isHidden = true
                    cell.progressview_util.progress = 1;
                    print("Calling Completed.....\(cell.name_label_util.text ?? "")")

                    //creating the notification content
                   // if #available(iOS 10.0, *) {
                        let content = UNMutableNotificationContent()
                        //adding title, subtitle, body and badge
                        content.title = "AZLip"
                        content.subtitle = "iOS Development is fun"
                        content.body = cell.name_label_util.text! + "File Successfully Uploaded!"
                        content.badge = 1
                        content.sound = UNNotificationSound.default()
                        
                        let string = cell.name_label_util.text! + "File Successfully Uploaded!"
                        let utterance = AVSpeechUtterance(string: string)
                        utterance.voice = AVSpeechSynthesisVoice(language: "en-US")
                        
                        let synth = AVSpeechSynthesizer()
                        synth.speak(utterance)
                        
                        //getting the notification trigger - it will be called after 5 seconds
                        let trigger = UNTimeIntervalNotificationTrigger(timeInterval: 5, repeats: false)
                        
                        //getting the notification request
                        let request = UNNotificationRequest(identifier: "SimplifiedIOSNotification", content: content, trigger: trigger)
                        
                        UNUserNotificationCenter.current().delegate = self
                        
                        //adding the notification to notification center
                        UNUserNotificationCenter.current().add(request, withCompletionHandler: nil)
                        
                    //} else {
                        
                        // Other Versions Handling Here
                    //}
                }
            })
        }
        
        var completionHandler: AWSS3TransferUtilityUploadCompletionHandlerBlock?
        completionHandler = { (task, error) -> Void in
            DispatchQueue.main.async(execute: {
                // Do something e.g. Alert a user for transfer completion.
                // On failed uploads, `error` contains the error object.
            })
        }
        
        let transferUtility = AWSS3TransferUtility.default()
                   transferUtility.uploadFile(url,
                                              bucket: bucket,
                                              key: key,
                                              contentType: contentType,
                                              expression: expression,
                                              completionHandler: completionHandler).continueWith {
                                              (task) -> AnyObject? in
                                                if let error = task.error {
                                                    DispatchQueue.main.async {
                                                        print("Error: \(error.localizedDescription)")
                                                    }
                                                    return nil
                                                }
                                                if let uploadTask = task.result {
                                                    self.uploadTask = uploadTask
                                                    DispatchQueue.main.async {
                                                        //self.tableView_util.reloadData()
                                                    }
                                                }
                                            return nil
                    }
    }
    
    // MARK - PLAY AND PAUSE BUTTON
    @objc func playpause(btn : UIButton){
        if btn.currentImage == UIImage(named: "pause.png") {
            btn.setImage(UIImage(named: "play.png"),  for:.normal)
            uploadTask?.suspend()
        }
        else {
            btn.setImage(UIImage(named: "pause.png"),  for:.normal)
            uploadTask?.resume()
        }
    }
    
    // MARK - FILE UPLOAD LOCAL NOTIFICATION
    func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        //displaying the ios local notification when app is in foreground
        completionHandler([.alert, .badge, .sound])
    }
    
    func Alert (Meesage: String){
        let alert = UIAlertController(title: "Alert", message: Meesage, preferredStyle: UIAlertControllerStyle.alert)
        alert.addAction(UIAlertAction(title: "ok", style: UIAlertActionStyle.default, handler: nil))
        self.present(alert, animated: true, completion: nil)
    }
    
    // MARK - APPLICATIONS STATUS HANDLER
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    }
    
    @objc func resumeyourtaskbackground(_ notification: Notification) {
        print("Resume + applicationDidEnterBackground")
        print("*************", tableArray)
    }
    
    @objc func resumeyourtask(_ notification: Notification) {
        uploadTask?.resume()
        print("Resume + applicationDidBecomeActive")
        UIApplication.shared.applicationIconBadgeNumber = 0
    }
    
    @objc func disconnectPaxiSocket(_ notification: Notification) {
        uploadTask?.suspend()
        print("Paused + applicationWillTerminate")
    }
}


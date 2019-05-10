
// upload image data

import { Request, Response, NextFunction } from 'express';
import * as HttpStatus from 'http-status-codes';
import util from 'util';
import multer from 'multer';
import * as path from 'path';



let Storage = multer.diskStorage({
  destination: function (req, file, callback) {
    let now = Date.now().toString();
    require('fs').mkdir('./uploads/', err => {
      callback(null, './uploads/');
    });
  },
  filename: function (req, file, callback) {
    callback(null, file.originalname.split('/').pop().trim());
  }
});
let upload = multer({ storage: Storage }).single('file'); //Field name and max count 



export class Controller {
 

  async upload(req: Request, res: Response, next: NextFunction) {
    console.log(req);
    upload(req, res, function (err) {
      if (err) {
        return res.end("Something went wrong!");
      } else {
        res.send({
          result: req.file
        })
      }
    });
  }

}

export default new Controller();



// swagger

/bom/upload:    
    post:
      tags:
      - BOM
      summary: "uploads an image"
      consumes:
      - "multipart/form-data"
      produces:
      - "application/json"
      parameters:
      - name: "file"
        in: "formData"
        description: "file to upload"
        required: false
        type: "file"
      responses:
        200:
          description: "successful operation"


// postman data
https://www.getpostman.com/collections/4b8c0970875315c837dd


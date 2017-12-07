# Example to use React-typeform

## Component.js
`
import React from 'react';

export default class Input extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return(
      <div className="form-group">
        <label>{this.props.label} {this.props.required ? <span>*</span> : ''}</label>
        <input className="form-control" type={this.props.type} name={this.props.name} value={this.props.value} required={this.props.required}/>
      </div>
    )
  }
}
`

## Form.js
`
import React from 'react';
import Typeform from 'react-typeform';

class App extends React.Component {

  onSubmit(e) {
    console.log(e);
  }

  render() {
    return (
      <TypeForm onSubmit={this.submit}>
        <Input type="text" label="Name" name="name" required/>
        <Input type="text" label="Fname" name="fname" required/>
      </TypeForm>
    );
  }
}

export default App;
`
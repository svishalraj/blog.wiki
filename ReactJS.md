**1. Table rendering issue**

I had an issue of rendering a table using the following snippet:

    public render() {
        return(
            <div className="row">
                <h2> Task List </h2>
                <table className="table">
                    <thead>
                      <tr>
                       <th> Id </th>
                       <th> Task Name </th>
                       <th> Start time </th>
                       <th> End time </th>
                      </tr>
                    </thead>
                    <tbody>
                    {
                        this.state.tasks.map((task: Task) => {
                            <TaskRow task={task}/>
                        })
                    }
                    </tbody>
                </table>
            </div>
        );
    }

And I changed to

    public render() {
        let rows = [];
        this.state.tasks.map(function(task: Task) {
            rows.push(<TaskRow task={task}/>)
        })
        return(
            <div className="row">
                <h2> Task List </h2>
                <table className="table">
                    <thead>
                      <tr>
                       <th> Id </th>
                       <th> Task Name </th>
                       <th> Start time </th>
                       <th> End time </th>
                      </tr>
                    </thead>
                    <tbody>
                        {rows}
                    </tbody>
                </table>
            </div>
        );
    }
